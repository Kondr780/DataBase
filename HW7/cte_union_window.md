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
<img width="1175" height="230" alt="image" src="https://github.com/user-attachments/assets/68bde3b9-9e14-4ebf-a34f-5faaeae61c1d" />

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
<img width="1567" height="472" alt="image" src="https://github.com/user-attachments/assets/9fd58e64-fca4-4c72-83ab-53194b6cc608" />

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
<img width="1170" height="720" alt="image" src="https://github.com/user-attachments/assets/7222eab4-529f-4ef9-a869-6b6da10e3b1d" />

## 2. Операции над результатами — по 1 запросу

**2.1. UNION:** названия исполнителей и жанров в одном списке без повторов.
```sql
SELECT name AS item FROM artist
UNION
SELECT name AS item FROM genre;
```
<img width="490" height="805" alt="image" src="https://github.com/user-attachments/assets/7f916672-dbf7-46cd-8492-0b7f12d5fd11" />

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
<img width="375" height="472" alt="image" src="https://github.com/user-attachments/assets/055db153-0281-4326-87a0-a30a3ceb6fcb" />

**2.3. EXCEPT:** исполнители, у которых нет ни одной песни с `explicit_content = TRUE`.
```sql
SELECT name FROM artist
EXCEPT
SELECT ar.name FROM artist ar
JOIN album al ON al.artist_id = ar.artist_id
JOIN song s ON s.album_id = al.album_id
WHERE s.explicit_content = TRUE;
```
<img width="390" height="130" alt="image" src="https://github.com/user-attachments/assets/ac1a962c-f452-4afa-8452-22734b3fd693" />

## 3. Оконные функции: PARTITION BY — 2 запроса

**3.1. Средняя длительность песен по каждому альбому, без сворачивания строк.**
```sql
SELECT title, album_id, duration_sec,
       ROUND(AVG(duration_sec) OVER (PARTITION BY album_id), 2) AS album_avg
FROM song;
```
<img width="1860" height="890" alt="image" src="https://github.com/user-attachments/assets/b85e8fa3-a6c6-4702-bf70-34b8f8467f52" />

**3.2. Количество песен каждого жанра рядом с каждой песней.**
```sql
SELECT g.name AS genre, s.title,
       COUNT(*) OVER (PARTITION BY g.genre_id) AS songs_in_genre
FROM song s
JOIN song_genre sg ON sg.song_id = s.song_id
JOIN genre g ON g.genre_id = sg.genre_id;
```
<img width="1620" height="885" alt="image" src="https://github.com/user-attachments/assets/fdb79be4-d84c-4576-b29a-3a1143d503ab" />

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
<img width="2575" height="815" alt="image" src="https://github.com/user-attachments/assets/dcfc227b-53cd-45af-b24d-78da9a1914db" />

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
<img width="1930" height="945" alt="image" src="https://github.com/user-attachments/assets/a1a8168c-01d7-4e11-9a71-6b04798cc9f1" />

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
<img width="2195" height="915" alt="image" src="https://github.com/user-attachments/assets/cc90b3d1-54cd-4494-bf10-63ff6832f7e7" />

**5.2. Сумма длительностей предыдущей, текущей и следующей песен.**
```sql
SELECT album_id, track_number, title,
       SUM(duration_sec) OVER (
           PARTITION BY album_id ORDER BY track_number
           ROWS BETWEEN 1 PRECEDING AND 1 FOLLOWING
       ) AS three_song_sum
FROM song;
```
<img width="1772" height="920" alt="image" src="https://github.com/user-attachments/assets/0356f777-7869-4ff8-88c8-8370a594c24a" />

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

<img width="1692" height="925" alt="image" src="https://github.com/user-attachments/assets/0b86429f-f5d7-43c0-a84f-9ca133d64f0d" />

**6.2. Количество песен с длительностью в пределах ±20 секунд от текущей.**
```sql
SELECT song_id, title, duration_sec,
       COUNT(*) OVER (
           ORDER BY duration_sec
           RANGE BETWEEN 20 PRECEDING AND 20 FOLLOWING
       ) AS near_duration_count
FROM song;
```
<img width="1750" height="927" alt="image" src="https://github.com/user-attachments/assets/727002b8-79eb-47f8-8a0e-d6da67a30065" />

## 7. Ранжирующие оконные функции — по 1 запросу

**7.1. ROW_NUMBER():** порядковый номер песни внутри альбома по убыванию длительности.
```sql
SELECT album_id, title, duration_sec,
       ROW_NUMBER() OVER (PARTITION BY album_id ORDER BY duration_sec DESC, song_id) AS row_num
FROM song;
```
<img width="1622" height="895" alt="image" src="https://github.com/user-attachments/assets/b200f5b7-61d9-4c87-9186-9161f27a96c6" />

**7.2. RANK():** рейтинг длительности песен с пропусками мест при равенстве.
```sql
SELECT title, duration_sec,
       RANK() OVER (ORDER BY duration_sec DESC) AS duration_rank
FROM song;
```
<img width="1385" height="895" alt="image" src="https://github.com/user-attachments/assets/dae6bac7-8d5d-4634-a7ee-28ea0219188d" />

**7.3. DENSE_RANK():** рейтинг без пропусков мест.
```sql
SELECT title, duration_sec,
       DENSE_RANK() OVER (ORDER BY duration_sec DESC) AS dense_duration_rank
FROM song;
```
<img width="1405" height="915" alt="image" src="https://github.com/user-attachments/assets/653f364c-e920-4781-82e4-3917f5633cc2" />

**7.4. NTILE(4):** разбивка песен на четыре группы по длительности.
```sql
SELECT title, duration_sec,
       NTILE(4) OVER (ORDER BY duration_sec DESC, song_id) AS quartile
FROM song;
```
<img width="1275" height="895" alt="image" src="https://github.com/user-attachments/assets/51cda427-6c60-4a56-9f1d-f167f42c3a56" />

**7.5. PERCENT_RANK():** относительный ранг от 0 до 1.
```sql
SELECT title, duration_sec,
       PERCENT_RANK() OVER (ORDER BY duration_sec) AS percent_rank_value
FROM song;
```

<img width="1395" height="885" alt="image" src="https://github.com/user-attachments/assets/7bbb7a68-2dfc-4667-a421-dd896fe6325a" />

**7.6. CUME_DIST():** доля строк с длительностью не больше текущей.
```sql
SELECT title, duration_sec,
       CUME_DIST() OVER (ORDER BY duration_sec) AS cumulative_distribution
FROM song;
```
<img width="1442" height="905" alt="image" src="https://github.com/user-attachments/assets/ea77aa3c-62f0-4b0d-82b1-f77a678552ae" />

## 8. Функции смещения — по 1 запросу

**8.1. LAG():** предыдущая песня по номеру в альбоме.
```sql
SELECT album_id, track_number, title,
       LAG(title) OVER (PARTITION BY album_id ORDER BY track_number) AS previous_song
FROM song;
```
<img width="1860" height="907" alt="image" src="https://github.com/user-attachments/assets/0fc2c71f-2719-4740-bd69-652fb41d2d5e" />

**8.2. LEAD():** следующая песня по номеру в альбоме.
```sql
SELECT album_id, track_number, title,
       LEAD(title) OVER (PARTITION BY album_id ORDER BY track_number) AS next_song
FROM song;
```
<img width="1760" height="905" alt="image" src="https://github.com/user-attachments/assets/26a019d7-1d92-472f-b2a8-68a381bce089" />

**8.3. FIRST_VALUE():** название самой длинной песни альбома.
```sql
SELECT album_id, title, duration_sec,
       FIRST_VALUE(title) OVER (
           PARTITION BY album_id ORDER BY duration_sec DESC, song_id
       ) AS longest_song
FROM song;
```
<img width="1855" height="925" alt="image" src="https://github.com/user-attachments/assets/123712f5-3e92-4f57-9c52-da236bae7827" />

**8.4. LAST_VALUE():** название самой короткой песни альбома (полная рамка обязательна).
```sql
SELECT album_id, title, duration_sec,
       LAST_VALUE(title) OVER (
           PARTITION BY album_id ORDER BY duration_sec DESC, song_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) AS shortest_song
FROM song;
```
<img width="1777" height="902" alt="image" src="https://github.com/user-attachments/assets/627a8863-7b74-4597-ba7b-6142c52f9aff" />

**8.5. NTH_VALUE():** вторая по длительности песня альбома.
```sql
SELECT album_id, title, duration_sec,
       NTH_VALUE(title, 2) OVER (
           PARTITION BY album_id ORDER BY duration_sec DESC, song_id
           ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
       ) AS second_longest_song
FROM song;
```
<img width="1850" height="910" alt="image" src="https://github.com/user-attachments/assets/a3d1a5d5-14d9-4a44-8f9a-10f85967d002" />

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
```
<img width="1670" height="365" alt="image" src="https://github.com/user-attachments/assets/3ad9878b-58e1-4a1f-b689-afab5c8a3527" />
