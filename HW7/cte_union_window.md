## 1. CTE — 3 запроса

**1.1. Средняя длительность песен Yeat и Playboi Carti.**
```sql
WITH artist_songs AS (
    SELECT ar.name, s.duration_sec
    FROM artist ar
    JOIN album al ON al.artist_id = ar.artist_id
    JOIN song s ON s.album_id = al.album_id
    WHERE ar.name IN ('Yeat', 'Playboi Carti')
)
SELECT name, ROUND(AVG(duration_sec), 2) AS avg_duration
FROM artist_songs
GROUP BY name;
```

**1.2. Исполнители, у которых минимум 3 песни.**
```sql
WITH song_counts AS (
    SELECT ar.artist_id, ar.name, COUNT(s.song_id) AS song_count
    FROM artist ar
    JOIN album al ON al.artist_id = ar.artist_id
    JOIN song s ON s.album_id = al.album_id
    GROUP BY ar.artist_id, ar.name
)
SELECT * FROM song_counts WHERE song_count >= 3;
```

**1.3. Песни длиннее средней длительности по каталогу (два CTE).**
```sql
WITH overall AS (
    SELECT AVG(duration_sec) AS avg_sec FROM song
), long_songs AS (
    SELECT title, duration_sec FROM song
    WHERE duration_sec > (SELECT avg_sec FROM overall)
)
SELECT * FROM long_songs ORDER BY duration_sec DESC;
```

## 2. Операции над результатами — по 1 запросу

**2.1. UNION:** названия исполнителей и жанров в одном списке без повторов.
```sql
SELECT name AS item FROM artist
UNION
SELECT name AS item FROM genre;
```

**2.2. INTERSECT:** артисты, у которых есть и песня короче 200 секунд, и другая длиннее 220 секунд.
```sql
SELECT ar.name
FROM artist ar JOIN album al ON al.artist_id = ar.artist_id
JOIN song s ON s.album_id = al.album_id
WHERE s.duration_sec < 200
INTERSECT
SELECT ar.name
FROM artist ar JOIN album al ON al.artist_id = ar.artist_id
JOIN song s ON s.album_id = al.album_id
WHERE s.duration_sec > 220;
```

**2.3. EXCEPT:** исполнители, у которых нет ни одной песни с `explicit_content = TRUE`.
```sql
SELECT name FROM artist
EXCEPT
SELECT ar.name FROM artist ar
JOIN album al ON al.artist_id = ar.artist_id
JOIN song s ON s.album_id = al.album_id
WHERE s.explicit_content = TRUE;
```

## 3. Оконные функции: PARTITION BY — 2 запроса

**3.1. Средняя длительность песен по каждому альбому, без сворачивания строк.**
```sql
SELECT title, album_id, duration_sec,
       ROUND(AVG(duration_sec) OVER (PARTITION BY album_id), 2) AS album_avg
FROM song;
```

**3.2. Количество песен каждого жанра рядом с каждой песней.**
```sql
SELECT g.name AS genre, s.title,
       COUNT(*) OVER (PARTITION BY g.genre_id) AS songs_in_genre
FROM song s
JOIN song_genre sg ON sg.song_id = s.song_id
JOIN genre g ON g.genre_id = sg.genre_id;
```

## 4. PARTITION BY + ORDER BY — 2 запроса

**4.1. Накопительная длительность песен внутри альбома.**
```sql
SELECT album_id, track_number, title, duration_sec,
       SUM(duration_sec) OVER (
           PARTITION BY album_id ORDER BY track_number
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_duration
FROM song;
```

**4.2. Накопительное количество песен внутри каждого жанра.**
```sql
SELECT g.name AS genre, s.song_id, s.title,
       COUNT(*) OVER (
           PARTITION BY g.genre_id ORDER BY s.song_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
       ) AS running_count
FROM song s
JOIN song_genre sg ON sg.song_id = s.song_id
JOIN genre g ON g.genre_id = sg.genre_id;
```

## 5. ROWS — 2 запроса

**5.1. Скользящая средняя по текущей и предыдущей песне в альбоме.**
```sql
SELECT album_id, track_number, title, duration_sec,
       ROUND(AVG(duration_sec) OVER (
           PARTITION BY album_id ORDER BY track_number
           ROWS BETWEEN 1 PRECEDING AND CURRENT ROW
       ), 2) AS moving_avg
FROM song;
```

**5.2. Сумма длительностей предыдущей, текущей и следующей песен.**
```sql
SELECT album_id, track_number, title,
       SUM(duration_sec) OVER (
           PARTITION BY album_id ORDER BY track_number
           ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
       ) AS three_song_sum
FROM song;
```

## 6. RANGE — 2 запроса

**6.1. Сумма длительностей песен, отличающихся от текущей не более чем на 30 секунд по меньшей стороне.**
```sql
SELECT song_id, title, duration_sec,
       SUM(duration_sec) OVER (
           ORDER BY duration_sec
           RANGE BETWEEN 30 PRECEDING AND CURRENT ROW
       ) AS sum_nearby
FROM song;
```

**6.2. Количество песен с длительностью в пределах ±20 секунд от текущей.**
```sql
SELECT song_id, title, duration_sec,
       COUNT(*) OVER (
           ORDER BY duration_sec
           RANGE BETWEEN 20 PRECEDING AND 20 FOLLOWING
       ) AS near_duration_count
FROM song;
```

## 7. Ранжирующие оконные функции — по 1 запросу

**7.1. ROW_NUMBER():** порядковый номер песни внутри альбома по убыванию длительности.
```sql
SELECT album_id, title, duration_sec,
       ROW_NUMBER() OVER (PARTITION BY album_id ORDER BY duration_sec DESC, song_id) AS row_num
FROM song;
```

**7.2. RANK():** рейтинг длительности песен с пропусками мест при равенстве.
```sql
SELECT title, duration_sec,
       RANK() OVER (ORDER BY duration_sec DESC) AS duration_rank
FROM song;
```

**7.3. DENSE_RANK():** рейтинг без пропусков мест.
```sql
SELECT title, duration_sec,
       DENSE_RANK() OVER (ORDER BY duration_sec DESC) AS dense_duration_rank
FROM song;
```

**7.4. NTILE(4):** разбивка песен на четыре группы по длительности.
```sql
SELECT title, duration_sec,
       NTILE(4) OVER (ORDER BY duration_sec DESC, song_id) AS quartile
FROM song;
```

**7.5. PERCENT_RANK():** относительный ранг от 0 до 1.
```sql
SELECT title, duration_sec,
       PERCENT_RANK() OVER (ORDER BY duration_sec) AS percent_rank_value
FROM song;
```

**7.6. CUME_DIST():** доля строк с длительностью не больше текущей.
```sql
SELECT title, duration_sec,
       CUME_DIST() OVER (ORDER BY duration_sec) AS cumulative_distribution
FROM song;
```

## 8. Функции смещения — по 1 запросу

**8.1. LAG():** предыдущая песня по номеру в альбоме.
```sql
SELECT album_id, track_number, title,
       LAG(title) OVER (PARTITION BY album_id ORDER BY track_number) AS previous_song
FROM song;
```

**8.2. LEAD():** следующая песня по номеру в альбоме.
```sql
SELECT album_id, track_number, title,
       LEAD(title) OVER (PARTITION BY album_id ORDER BY track_number) AS next_song
FROM song;
```

**8.3. FIRST_VALUE():** название самой длинной песни альбома.
```sql
SELECT album_id, title, duration_sec,
       FIRST_VALUE(title) OVER (
           PARTITION BY album_id ORDER BY duration_sec DESC, song_id
       ) AS longest_song
FROM song;
```

**8.4. LAST_VALUE():** название самой короткой песни альбома (полная рамка обязательна).
```sql
SELECT album_id, title, duration_sec,
       LAST_VALUE(title) OVER (
           PARTITION BY album_id ORDER BY duration_sec DESC, song_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) AS shortest_song
FROM song;
```

**8.5. NTH_VALUE():** вторая по длительности песня альбома.
```sql
SELECT album_id, title, duration_sec,
       NTH_VALUE(title, 2) OVER (
           PARTITION BY album_id ORDER BY duration_sec DESC, song_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) AS second_longest_song
FROM song;
```

## 9. Дополнительная тренировка: подзапрос + оконная функция

**Найти песни, которые длиннее средней песни своего альбома, и пронумеровать их по длительности внутри альбома.**

Здесь есть **коррелирующий подзапрос** в `WHERE` и **оконная функция** в `SELECT`:
```sql
SELECT s.album_id, s.title, s.duration_sec,
       ROW_NUMBER() OVER (
           PARTITION BY s.album_id ORDER BY s.duration_sec DESC, s.song_id
       ) AS pos
FROM song s
WHERE s.duration_sec > (
    SELECT AVG(s2.duration_sec)
    FROM song s2
    WHERE s2.album_id = s.album_id
);