## 1. Подзапрос в `SELECT`


**1.1. Вывести песни и среднюю длительность всех песен.**


```sql
SELECT title,
       duration_sec,
       (SELECT AVG(duration_sec) FROM song) AS average_duration
FROM song;
```


**1.2. Вывести альбомы и общее количество песен в базе.**


```sql
SELECT title AS album_title,
       (SELECT COUNT(*) FROM song) AS total_songs
FROM album;
```


## 2. Подзапрос в `FROM`


**2.1. Вывести альбомы и количество песен в каждом.**


```sql
SELECT a.title AS album_title,
       song_counts.songs_count
FROM album AS a
JOIN (
    SELECT album_id,
           COUNT(*) AS songs_count
    FROM song
    GROUP BY album_id
) AS song_counts ON song_counts.album_id = a.album_id
ORDER BY a.title;
```


**2.2. Вывести жанры, к которым привязаны песни, и количество песен в каждом жанре.**


```sql
SELECT g.name AS genre_name,
       genre_counts.songs_count
FROM genre AS g
JOIN (
    SELECT genre_id,
           COUNT(*) AS songs_count
    FROM song_genre
    GROUP BY genre_id
) AS genre_counts ON genre_counts.genre_id = g.genre_id
ORDER BY g.name;
```


## 3. Подзапрос в `WHERE`


**3.1. Найти песни, длительность которых больше средней длительности всех песен.**


```sql
SELECT title, duration_sec
FROM song
WHERE duration_sec > (
    SELECT AVG(duration_sec)
    FROM song
);
```


**3.2. Вывести альбомы, выпущенные позже среднего года выпуска альбомов.**


```sql
SELECT title, release_year
FROM album
WHERE release_year > (
    SELECT AVG(release_year)
    FROM album
);
```


## 4. Подзапрос в `HAVING`


**4.1. Найти исполнителей, у которых альбомов больше, чем среднее количество альбомов на исполнителя.**


```sql
SELECT ar.name AS artist_name,
       COUNT(a.album_id) AS albums_count
FROM artist AS ar
JOIN album AS a ON a.artist_id = ar.artist_id
GROUP BY ar.artist_id, ar.name
HAVING COUNT(a.album_id) > (
    SELECT AVG(artist_album_counts.albums_count)
    FROM (
        SELECT COUNT(*) AS albums_count
        FROM album
        GROUP BY artist_id
    ) AS artist_album_counts
)
ORDER BY albums_count DESC;
```


**4.2. Найти жанры, количество песен в которых больше среднего количества песен на жанр.**


```sql
SELECT g.name AS genre_name,
       COUNT(sg.song_id) AS songs_count
FROM genre AS g
JOIN song_genre AS sg ON sg.genre_id = g.genre_id
GROUP BY g.genre_id, g.name
HAVING COUNT(sg.song_id) > (
    SELECT AVG(genre_song_counts.songs_count)
    FROM (
        SELECT COUNT(*) AS songs_count
        FROM song_genre
        GROUP BY genre_id
    ) AS genre_song_counts
)
ORDER BY songs_count DESC;
```


## 5. Оператор `ALL`


`ALL` сравнивает значение со всеми значениями, возвращёнными подзапросом.


**5.1. Найти альбомы, выпущенные позже всех альбомов Nirvana.**


```sql
SELECT title, release_year
FROM album
WHERE release_year > ALL (
    SELECT a.release_year
    FROM album AS a
    JOIN artist AS ar ON ar.artist_id = a.artist_id
    WHERE ar.name = 'Nirvana'
);
```


**5.2. Найти песни, которые длиннее каждой песни из альбома `Abbey Road`.**


```sql
SELECT title, duration_sec
FROM song
WHERE duration_sec > ALL (
    SELECT s.duration_sec
    FROM song AS s
    JOIN album AS a ON a.album_id = s.album_id
    WHERE a.title = 'Abbey Road'
);
```


## 6. Оператор `IN`


**6.1. Вывести исполнителей, у которых есть альбомы, выпущенные после 1990 года.**


```sql
SELECT name
FROM artist
WHERE artist_id IN (
    SELECT artist_id
    FROM album
    WHERE release_year > 1990
);
```


**6.2. Вывести песни, которым назначен жанр `Grunge`.**


```sql
SELECT title
FROM song
WHERE song_id IN (
    SELECT sg.song_id
    FROM song_genre AS sg
    JOIN genre AS g ON g.genre_id = sg.genre_id
    WHERE g.name = 'Grunge'
);
```


## 7. Оператор `ANY`


`ANY` сравнивает значение хотя бы с одним из значений, возвращённых подзапросом.


**7.1. Найти песни, которые длиннее хотя бы одной песни из альбома `Abbey Road`.**


```sql
SELECT title, duration_sec
FROM song
WHERE duration_sec > ANY (
    SELECT s.duration_sec
    FROM song AS s
    JOIN album AS a ON a.album_id = s.album_id
    WHERE a.title = 'Abbey Road'
);
```


**7.2. Найти альбомы, выпущенные позже хотя бы одного альбома Nirvana.**


```sql
SELECT title, release_year
FROM album
WHERE release_year > ANY (
    SELECT a.release_year
    FROM album AS a
    JOIN artist AS ar ON ar.artist_id = a.artist_id
    WHERE ar.name = 'Nirvana'
);
```


## 8. Оператор `EXISTS`


**8.1. Вывести исполнителей, у которых есть хотя бы один альбом.**


```sql
SELECT ar.name
FROM artist AS ar
WHERE EXISTS (
    SELECT 1
    FROM album AS a
    WHERE a.artist_id = ar.artist_id
);
```


**8.2. Вывести альбомы, в которых есть хотя бы одна песня длиннее пяти минут.**


```sql
SELECT a.title
FROM album AS a
WHERE EXISTS (
    SELECT 1
    FROM song AS s
    WHERE s.album_id = a.album_id
      AND s.duration_sec > 300
);
```


## 9. Сравнение по нескольким столбцам


**9.1. Вывести песни, у которых пара `(album_id, track_number)` совпадает с последней песней в соответствующем альбоме.**


```sql
SELECT title, album_id, track_number
FROM song
WHERE (album_id, track_number) IN (
    SELECT album_id,
           MAX(track_number)
    FROM song
    GROUP BY album_id
);
```


**9.2. Вывести альбомы, которые идут после самого раннего альбома при сортировке сначала по году, затем по идентификатору.**


```sql
SELECT title, release_year, album_id
FROM album
WHERE (release_year, album_id) > (
    SELECT release_year, album_id
    FROM album
    ORDER BY release_year, album_id
    LIMIT 1
)
ORDER BY release_year, album_id;
```


## 10. Коррелированные подзапросы


Коррелированный подзапрос использует значение из строки внешнего запроса.


**10.1. Вывести каждого исполнителя и количество его альбомов, включая исполнителей без альбомов.**


```sql
SELECT ar.name AS artist_name,
       (
           SELECT COUNT(*)
           FROM album AS a
           WHERE a.artist_id = ar.artist_id
       ) AS albums_count
FROM artist AS ar
ORDER BY ar.name;
```


**10.2. Вывести каждый альбом и количество песен в нём.**


```sql
SELECT a.title AS album_title,
       (
           SELECT COUNT(*)
           FROM song AS s
           WHERE s.album_id = a.album_id
       ) AS songs_count
FROM album AS a
ORDER BY a.title;
```


**10.3. Найти песни, длительность которых больше средней длительности песен в их альбоме.**


```sql
SELECT s.title,
       s.duration_sec,
       s.album_id
FROM song AS s
WHERE s.duration_sec > (
    SELECT AVG(s2.duration_sec)
    FROM song AS s2
    WHERE s2.album_id = s.album_id
)
ORDER BY s.album_id, s.track_number;
```


**10.4. Вывести жанры и количество песен каждого жанра.**


```sql
SELECT g.name AS genre_name,
       (
           SELECT COUNT(*)
           FROM song_genre AS sg
           WHERE sg.genre_id = g.genre_id
       ) AS songs_count
FROM genre AS g
ORDER BY g.name;
```


**10.5. Найти альбомы, в которых есть песня длиннее средней длительности песен именно этого альбома.**


```sql
SELECT a.title AS album_title
FROM album AS a
WHERE EXISTS (
    SELECT 1
    FROM song AS s
    WHERE s.album_id = a.album_id
      AND s.duration_sec > (
          SELECT AVG(s2.duration_sec)
          FROM song AS s2
          WHERE s2.album_id = a.album_id
      )
)
ORDER BY a.title;
```