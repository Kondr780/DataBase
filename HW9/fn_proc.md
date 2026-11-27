# 1. Хранимые процедуры

## 1.1. Добавление исполнителя

```sql
CREATE OR REPLACE PROCEDURE add_artist(
    p_name VARCHAR(50),
    p_formed_year INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO artist(name, formed_year)
    VALUES (p_name, p_formed_year);
END;
$$;

CALL add_artist('Linkin Park', 1996);
```

## 1.2. Обновление длительности песни

```sql
CREATE OR REPLACE PROCEDURE update_song_duration(
    p_song_id INT,
    p_duration INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    UPDATE song
    SET duration_sec = p_duration
    WHERE song_id = p_song_id;
END;
$$;

CALL update_song_duration(1, 240);
```

## 1.3. Удаление песни

```sql
CREATE OR REPLACE PROCEDURE delete_song(
    p_song_id INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    DELETE FROM song
    WHERE song_id = p_song_id;
END;
$$;

CALL delete_song(1);
```

## Просмотр всех пользовательских процедур

```sql
SELECT routine_name
FROM information_schema.routines
WHERE routine_type = 'PROCEDURE'
AND routine_schema = 'public';
```

# 2. Хранимые функции

## 2.1. Получение названия песни по ID

```sql
CREATE OR REPLACE FUNCTION get_song_title(
    p_song_id INT
)
RETURNS TEXT
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN (
        SELECT title
        FROM song
        WHERE song_id = p_song_id
    );
END;
$$;

SELECT get_song_title(1);
```

## 2.2. Перевод секунд в минуты

```sql
CREATE OR REPLACE FUNCTION seconds_to_minutes(
    p_seconds INT
)
RETURNS NUMERIC
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN p_seconds / 60.0;
END;
$$;

SELECT seconds_to_minutes(240);
```

## 2.3. Получение года выпуска альбома

```sql
CREATE OR REPLACE FUNCTION get_release_year(
    p_album_id INT
)
RETURNS INT
LANGUAGE plpgsql
AS $$
BEGIN
    RETURN (
        SELECT release_year
        FROM album
        WHERE album_id = p_album_id
    );
END;
$$;

SELECT get_release_year(1);
```

# 3. Функции с переменными

## 3.1. Подсчёт количества альбомов исполнителя

```sql
CREATE OR REPLACE FUNCTION count_albums(
    p_artist_id INT
)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
    album_count INT;
BEGIN
    SELECT COUNT(*) INTO album_count
    FROM album
    WHERE artist_id = p_artist_id;

    RETURN album_count;
END;
$$;

SELECT count_albums(1);
```

## 3.2. Подсчёт общей длительности альбома

```sql
CREATE OR REPLACE FUNCTION album_duration(
    p_album_id INT
)
RETURNS BIGINT
LANGUAGE plpgsql
AS $$
DECLARE
    total_duration BIGINT;
BEGIN
    SELECT COALESCE(SUM(duration_sec), 0)
    INTO total_duration
    FROM song
    WHERE album_id = p_album_id;

    RETURN total_duration;
END;
$$;

SELECT album_duration(1);
```

## 3.3. Подсчёт количества жанров песни

```sql
CREATE OR REPLACE FUNCTION count_song_genres(
    p_song_id INT
)
RETURNS INT
LANGUAGE plpgsql
AS $$
DECLARE
    genre_count INT;
BEGIN
    SELECT COUNT(*) INTO genre_count
    FROM song_genre
    WHERE song_id = p_song_id;

    RETURN genre_count;
END;
$$;

SELECT count_song_genres(1);
```

## Просмотр всех пользовательских функций

```sql
SELECT routine_name
FROM information_schema.routines
WHERE routine_type = 'FUNCTION'
AND routine_schema = 'public';
```

# 4. DO

Подсчёт общего количества песен в базе данных.

```sql
DO $$
DECLARE
    song_count INT;
BEGIN
    SELECT COUNT(*) INTO song_count
    FROM song;

    RAISE NOTICE 'Количество песен: %', song_count;
END;
$$ LANGUAGE plpgsql;
```

# 5. IF

Определение того, является ли песня длинной.

```sql
CREATE OR REPLACE FUNCTION is_long_song(
    p_duration INT
)
RETURNS BOOLEAN
LANGUAGE plpgsql
AS $$
BEGIN
    IF p_duration > 300 THEN
        RETURN TRUE;
    ELSE
        RETURN FALSE;
    END IF;
END;
$$;

SELECT is_long_song(350);
```

# 6. CASE

Определение категории песни по длительности.

```sql
CREATE OR REPLACE FUNCTION song_category(
    p_duration INT
)
RETURNS TEXT
LANGUAGE plpgsql
AS $$
BEGIN
    CASE
        WHEN p_duration < 180 THEN
            RETURN 'Короткая';
        WHEN p_duration <= 300 THEN
            RETURN 'Средняя';
        ELSE
            RETURN 'Длинная';
    END CASE;
END;
$$;

SELECT song_category(240);
```

# 7. WHILE

Добавление нескольких тестовых исполнителей.

```sql
CREATE OR REPLACE PROCEDURE add_test_artists(
    p_count INT
)
LANGUAGE plpgsql
AS $$
DECLARE
    i INT := 1;
BEGIN
    WHILE i <= p_count LOOP
        INSERT INTO artist(name, formed_year)
        VALUES ('Artist ' || i, 2020);

        i := i + 1;
    END LOOP;
END;
$$;

CALL add_test_artists(5);
```

# 8. Блок EXCEPTION

Обработка ошибки при добавлении уже существующего жанра.

```sql
CREATE OR REPLACE PROCEDURE add_genre(
    p_name VARCHAR(50)
)
LANGUAGE plpgsql
AS $$
BEGIN
    INSERT INTO genre(name)
    VALUES (p_name);

EXCEPTION
    WHEN unique_violation THEN
        RAISE NOTICE 'Такой жанр уже существует';
END;
$$;

CALL add_genre('Rock');
CALL add_genre('Rock');
```

# 9. Оператор RAISE

Проверка существования исполнителя по ID.

```sql
CREATE OR REPLACE PROCEDURE check_artist(
    p_artist_id INT
)
LANGUAGE plpgsql
AS $$
BEGIN
    IF NOT EXISTS (
        SELECT 1
        FROM artist
        WHERE artist_id = p_artist_id
    ) THEN
        RAISE EXCEPTION 'Исполнитель не найден';
    ELSE
        RAISE NOTICE 'Исполнитель найден';
    END IF;
END;
$$;

CALL check_artist(1);
```
