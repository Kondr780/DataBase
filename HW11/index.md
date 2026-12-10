# HW11. Индексы в MusicDB

## Подготовка данных

Исходные 21 песня — из HW2 (схема hw11_source). Для каждой создал 20 000 вариантов.

```sql
CREATE SCHEMA hw11;
CREATE TABLE hw11.song AS
SELECT track_id AS song_id, title, duration_sec, track_number, album_id
FROM hw11_source.song ORDER BY track_id;

INSERT INTO hw11.song
SELECT 21 + (n - 1) * 21 + s.track_id,
       title || ' [v' || lpad(n::text, 5, '0') || ']',
       duration_sec, track_number, album_id
FROM generate_series(1, 20000) AS g(n)
CROSS JOIN hw11_source.song s
ORDER BY n, s.track_id;

VACUUM (ANALYZE) hw11.song;
SELECT count(*) FROM hw11.song;
```

Получилось **420 021 запись**. Индексов на тестовой таблице пока нет.

---

## 1. Запросы без индексов

**1.1. Длительность больше 800 секунд**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM hw11.song WHERE duration_sec > 800;
```

Seq Scan, 20 001 строка.

**1.2. Точное название песни**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM hw11.song WHERE title = 'Time [v00001]';
```

Seq Scan, одно совпадение.

**1.3. Название заканчивается на « [v00001]»**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM hw11.song WHERE title LIKE '% [v00001]';
```

Seq Scan, 21 совпадение.

**1.4. Название начинается с «Come Together»**

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM hw11.song WHERE title LIKE 'Come Together%';
```

Seq Scan, 20 001 строка. Каждый из четырёх запросов проверил всю таблицу.

---

## 2. Проверка B-tree

```sql
CREATE INDEX hw11_song_duration_btree ON hw11.song (duration_sec);
CREATE INDEX hw11_song_title_btree ON hw11.song (title text_pattern_ops);
CREATE INDEX hw11_song_album_btree ON hw11.song (album_id);
```

В 1.1 и 1.4 — Bitmap Heap Scan; в 1.2 — Index Scan. В 1.3 остался Seq Scan. Индекс album_id нужен для дополнительного задания.

---

## 3. Проверка Hash

```sql
DROP INDEX hw11.hw11_song_duration_btree,
           hw11.hw11_song_title_btree, hw11.hw11_song_album_btree;
CREATE INDEX hw11_song_duration_hash ON hw11.song USING hash (duration_sec);
CREATE INDEX hw11_song_title_hash ON hw11.song USING hash (title);
```

Hash использовался только в 1.2: Index Scan. Для > и LIKE он не подходит.

---

## 4. Результаты замеров

PostgreSQL 18.6, прогрев и пять повторов. Указана медиана Execution Time. Буферы — shared hit + shared read; read во всех случаях равен 0. Перед измерениями:

```sql
SET max_parallel_workers_per_gather = 0;
SET jit = off;
```

**Длительность > 800**

- Без индекса: Seq Scan, 29,062 мс, 3715 буферов.
- B-tree: Bitmap Heap Scan, 13,963 мс, 3735 буферов.
- Hash: Seq Scan, 50,196 мс, 3715 буферов.

**Равенство названия**

- Без индекса: Seq Scan, 28,777 мс, 3715 буферов.
- B-tree: Index Scan, 0,054 мс, 4 буферов.
- Hash: Index Scan, 0,021 мс, 3 буферов.

**Суффикс названия**

- Без индекса: Seq Scan, 73,745 мс, 3715 буферов.
- B-tree: Seq Scan, 86,950 мс, 3715 буферов.
- Hash: Seq Scan, 58,810 мс, 3715 буферов.

**Префикс названия**

- Без индекса: Seq Scan, 54,019 мс, 3715 буферов.
- B-tree: Bitmap Heap Scan, 23,451 мс, 3861 буферов.
- Hash: Seq Scan, 39,916 мс, 3715 буферов.

B-tree ускорил >, = и префикс. Для > и префикса буферов больше, но проверок строк меньше. Разница времени одинакового Seq Scan — колебания условий, не эффект индекса.

---

## 5. Составной индекс

Выбрал песни альбома № 7 длительнее 380 секунд.

```sql
DROP INDEX hw11.hw11_song_duration_hash, hw11.hw11_song_title_hash;
CREATE INDEX hw11_song_album_duration
ON hw11.song (album_id, duration_sec);

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM hw11.song
WHERE album_id = 7 AND duration_sec > 380;
```

Bitmap Heap Scan: 20 001 строка, **11,222 мс**, 3735 буферов. Без индексов — 51,110 мс; с двумя отдельными B-tree — 20,962 мс и 3855 буферов. Оба условия попали в Index Cond; пересечение bitmap не требуется.
