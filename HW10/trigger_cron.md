## 1. Триггеры

### Запрос 1. BEFORE / NEW / ROW

Привести имя исполнителя к аккуратному виду перед добавлением: убрать пробелы по краям и привести к нижнему регистру.

```sql
CREATE OR REPLACE FUNCTION normalize_artist_name()
RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.name := lower(trim(regexp_replace(NEW.name, '[[:space:]]+', ' ', 'g')));
    RETURN NEW;
END;
$$;

CREATE OR REPLACE TRIGGER normalize_artist_name_trigger
BEFORE INSERT ON artist
FOR EACH ROW
EXECUTE FUNCTION normalize_artist_name();

BEGIN;
INSERT INTO artist (name, formed_year)
VALUES ('  The   TEST   Band  ', 2020)
RETURNING artist_id, name;
ROLLBACK;
```
<img width="782" height="132" alt="image" src="https://github.com/user-attachments/assets/b8863fda-a4a0-45f5-aac6-6cb34027d01d" />

### Запрос 2. BEFORE / NEW / ROW

Убрать лишние пробелы в названии альбома перед вставкой.

```sql
CREATE OR REPLACE FUNCTION normalize_album_title()
RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    NEW.title := trim(regexp_replace(NEW.title, '[[:space:]]+', ' ', 'g'));
    RETURN NEW;
END;
$$;

CREATE OR REPLACE TRIGGER normalize_album_title_trigger
BEFORE INSERT ON album
FOR EACH ROW
EXECUTE FUNCTION normalize_album_title();

BEGIN;
INSERT INTO album (title, release_year, artist_id)
VALUES ('  Новый   альбом  ', 2026, 1)
RETURNING album_id, title;
ROLLBACK;
```
<img width="837" height="135" alt="image" src="https://github.com/user-attachments/assets/75ce589f-bbd1-49e8-b3d9-548756f9446b" />

### Запрос 3. AFTER / OLD, NEW / ROW

Сохранить старый и новый год основания исполнителя при изменении.

```sql
CREATE TABLE IF NOT EXISTS artist_year_history (
    artist_id integer NOT NULL,
    old_year integer,
    new_year integer,
    changed_at timestamptz NOT NULL DEFAULT now()
);

CREATE OR REPLACE FUNCTION log_artist_year_change()
RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    INSERT INTO artist_year_history (artist_id, old_year, new_year)
    VALUES (OLD.artist_id, OLD.formed_year, NEW.formed_year);
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER log_artist_year_change_trigger
AFTER UPDATE OF formed_year ON artist
FOR EACH ROW
WHEN (OLD.formed_year IS DISTINCT FROM NEW.formed_year)
EXECUTE FUNCTION log_artist_year_change();

BEGIN;
UPDATE artist
SET formed_year = formed_year + 1
WHERE artist_id = 1;

SELECT artist_id, old_year, new_year
FROM artist_year_history
WHERE artist_id = 1
ORDER BY changed_at DESC
LIMIT 5;
ROLLBACK;
```
<img width="1780" height="145" alt="image" src="https://github.com/user-attachments/assets/500e2137-5402-4031-b39b-0f0e764714b9" />

### Запрос 4. AFTER / OLD / ROW

Вывести название и длительность удалённой песни.

```sql
CREATE OR REPLACE FUNCTION report_removed_song()
RETURNS trigger
LANGUAGE plpgsql AS $$
BEGIN
    RAISE NOTICE 'Удалена песня: %, длительность: % сек.',
        OLD.title, OLD.duration_sec;
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER report_removed_song_trigger
AFTER DELETE ON song
FOR EACH ROW
EXECUTE FUNCTION report_removed_song();

BEGIN;
INSERT INTO song (song_id, title, duration_sec, track_number, album_id)
VALUES (-1001, 'Тестовая песня', 180, 99, 1);

DELETE FROM song WHERE song_id = -1001;
ROLLBACK;
```
<img width="1760" height="145" alt="image" src="https://github.com/user-attachments/assets/f5efe256-7b0c-4cdb-b6bf-bfb854e8cb76" />

### Запрос 5. AFTER / STATEMENT

После массового обновления длительности песен один раз вывести количество изменённых строк.

```sql
CREATE OR REPLACE FUNCTION report_song_duration_changes()
RETURNS trigger
LANGUAGE plpgsql AS $$
DECLARE
    v_count bigint;
BEGIN
    SELECT COUNT(*)
    INTO v_count
    FROM old_songs o
    JOIN new_songs n ON n.song_id = o.song_id
    WHERE o.duration_sec IS DISTINCT FROM n.duration_sec;

    RAISE NOTICE 'Изменена длительность песен: %', v_count;
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER report_song_duration_changes_trigger
AFTER UPDATE ON song
REFERENCING OLD TABLE AS old_songs NEW TABLE AS new_songs
FOR EACH STATEMENT
EXECUTE FUNCTION report_song_duration_changes();

BEGIN;
UPDATE song
SET duration_sec = duration_sec + 1
WHERE album_id = 1;
ROLLBACK;
```
<img width="1755" height="142" alt="image" src="https://github.com/user-attachments/assets/4dc37ba8-0d7d-422a-ab38-c905d4c3d3e8" />

### Запрос 6. AFTER / OLD / STATEMENT

После удаления нескольких связей песен с жанрами вывести общее число удалённых связей.

```sql
CREATE OR REPLACE FUNCTION report_removed_song_genres()
RETURNS trigger
LANGUAGE plpgsql AS $$
DECLARE
    v_count bigint;
BEGIN
    SELECT COUNT(*)
    INTO v_count
    FROM removed_song_genres;

    RAISE NOTICE 'Удалено связей песня-жанр: %', v_count;
    RETURN NULL;
END;
$$;

CREATE OR REPLACE TRIGGER report_removed_song_genres_trigger
AFTER DELETE ON song_genre
REFERENCING OLD TABLE AS removed_song_genres
FOR EACH STATEMENT
EXECUTE FUNCTION report_removed_song_genres();

BEGIN;
DELETE FROM song_genre
WHERE song_id IN (
    SELECT song_id
    FROM song_genre
    LIMIT 2
);
ROLLBACK;
```
<img width="1727" height="140" alt="image" src="https://github.com/user-attachments/assets/45542790-c98b-4799-96c4-66bdc5aad854" />

### Запрос 7. Отображение списка триггеров

Посмотреть пользовательские триггеры текущей схемы с событием, моментом и уровнем срабатывания.

```sql
SELECT
    trigger_name,
    event_manipulation AS event,
    action_timing AS timing,
    action_orientation AS level,
    event_object_table AS table_name
FROM information_schema.triggers
WHERE trigger_schema = current_schema()
ORDER BY event_object_table, trigger_name;
```
<img width="2622" height="660" alt="image" src="https://github.com/user-attachments/assets/f93568f9-a040-4751-9d9a-69544d1a0ee5" />

## 2. Задания по расписанию

### Запрос 8. Раз в минуту обновлять сводку количества песен по альбомам

```sql
CREATE EXTENSION IF NOT EXISTS pg_cron;

CREATE MATERIALIZED VIEW IF NOT EXISTS song_count_by_album AS
SELECT
    a.album_id,
    a.title,
    COUNT(s.song_id) AS song_count
FROM album AS a
LEFT JOIN song AS s ON s.album_id = a.album_id
GROUP BY a.album_id, a.title;

SELECT cron.schedule(
    'hw10_song_album_summary',
    '* * * * *',
    $$REFRESH MATERIALIZED VIEW public.song_count_by_album$$
) AS job_id;
```
<img width="422" height="160" alt="image" src="https://github.com/user-attachments/assets/71635215-46ac-4a01-80f1-37c0da341cb5" />

### Запрос 9. Каждые две минуты обновлять сводку количества песен по исполнителям

```sql
CREATE MATERIALIZED VIEW IF NOT EXISTS song_count_by_artist AS
SELECT
    ar.artist_id,
    ar.name,
    COUNT(s.song_id) AS song_count
FROM artist AS ar
LEFT JOIN album AS al ON al.artist_id = ar.artist_id
LEFT JOIN song AS s ON s.album_id = al.album_id
GROUP BY ar.artist_id, ar.name;

SELECT cron.schedule(
    'hw10_artist_song_summary',
    '*/2 * * * *',
    $$REFRESH MATERIALIZED VIEW public.song_count_by_artist$$
) AS job_id;
```
<img width="420" height="137" alt="image" src="https://github.com/user-attachments/assets/bd09b904-e043-431c-bc47-c5d9c5032224" />

### Запрос 10. Каждые три минуты удалять записи истории старше 90 дней

```sql
SELECT cron.schedule(
    'hw10_artist_history_cleanup',
    '*/3 * * * *',
    $$DELETE FROM public.artist_year_history
      WHERE changed_at < now() - interval '90 days'$$
) AS job_id;
```
<img width="442" height="155" alt="image" src="https://github.com/user-attachments/assets/c46b37c5-820c-4020-8b96-867923207aac" />

### Запрос 11. Посмотреть настройки заданий

```sql
SELECT jobid, jobname, schedule, active
FROM cron.job
WHERE jobname IN (
    'hw10_song_album_summary',
    'hw10_artist_song_summary',
    'hw10_artist_history_cleanup'
)
ORDER BY jobid;
```
<img width="1990" height="255" alt="image" src="https://github.com/user-attachments/assets/c7a6efc9-94d7-4c05-ad70-4a2a18d1c30a" />

### Запрос 12. Посмотреть последнее выполнение каждого задания

```sql
SELECT DISTINCT ON (j.jobid)
    j.jobname,
    r.start_time,
    r.status,
    r.return_message
FROM cron.job AS j
JOIN cron.job_run_details AS r USING (jobid)
WHERE j.jobname IN (
    'hw10_song_album_summary',
    'hw10_artist_song_summary',
    'hw10_artist_history_cleanup'
)
ORDER BY j.jobid, r.runid DESC;
```
<img width="2765" height="270" alt="image" src="https://github.com/user-attachments/assets/23a228af-6298-4b2e-bdf7-35fb3a191a8b" />
