## 1. Подзапрос в `SELECT`


**1.1. Вывести песни и среднюю длительность всех песен.**


```sql
SELECT title,
       duration_sec,
       (SELECT AVG(duration_sec) FROM song) AS average_duration
FROM song;
```
<img width="2033" height="1085" alt="image" src="https://github.com/user-attachments/assets/b1d80042-6a86-42e2-b698-5ce61575f54c" />


**1.2. Вывести альбомы и общее количество песен в базе.**



```sql
SELECT title AS album_title,
       (SELECT COUNT(*) FROM song) AS total_songs
FROM album;
```
<img width="1370" height="390" alt="image" src="https://github.com/user-attachments/assets/4a0d9e8f-f16d-4dd0-be31-bd2e742ac7e5" />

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
<img width="1153" height="395" alt="image" src="https://github.com/user-attachments/assets/b0ecc1ee-56b3-477c-aa99-ae092795ce3f" />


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
<img width="943" height="427" alt="image" src="https://github.com/user-attachments/assets/98057d4d-a7ea-4858-83e6-60cd6a964f10" />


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
<img width="1040" height="545" alt="image" src="https://github.com/user-attachments/assets/534a1c15-8d5f-4210-89e4-626db29bae46" />


**3.2. Вывести альбомы, выпущенные позже среднего года выпуска альбомов.**


```sql
SELECT title, release_year
FROM album
WHERE release_year > (
    SELECT AVG(release_year)
    FROM album
);
```

<img width="1163" height="287" alt="image" src="https://github.com/user-attachments/assets/a8bcd727-c3a6-440a-8337-4e4e9495ed0c" />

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
<img width="1134" height="142" alt="image" src="https://github.com/user-attachments/assets/db968027-7519-4b84-a57f-d8ed4349c2a3" />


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
<img width="1120" height="214" alt="image" src="https://github.com/user-attachments/assets/f68f4ff5-bb92-46ac-b994-2d704f0e4843" />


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
<img width="862" height="130" alt="image" src="https://github.com/user-attachments/assets/631e7b55-52ed-4aeb-a5e1-136037251ac6" />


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
<img width="1045" height="465" alt="image" src="https://github.com/user-attachments/assets/6543e0af-cd98-48a5-b6da-9164b4bc0751" />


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
<img width="389" height="202" alt="image" src="https://github.com/user-attachments/assets/6c8289dd-4dcb-4cd4-9c3c-c64393764945" />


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
<img width="560" height="472" alt="image" src="https://github.com/user-attachments/assets/1c958b51-d1c4-413b-be7c-6f1453c1bcc8" />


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
<img width="1049" height="950" alt="image" src="https://github.com/user-attachments/assets/4278b1e6-7266-499e-b100-b03d7f6187be" />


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
<img width="1166" height="202" alt="image" src="https://github.com/user-attachments/assets/240fb30c-b1cd-4ab7-9df6-cd94dbcaab8f" />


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
<img width="360" height="335" alt="image" src="https://github.com/user-attachments/assets/9aba2a31-30f7-4300-9d6c-ed1cd97a3e9f" />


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
<img width="504" height="282" alt="image" src="https://github.com/user-attachments/assets/b7ac86cf-2b69-4317-8106-6d2229723c4c" />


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
<img width="1722" height="403" alt="image" src="https://github.com/user-attachments/assets/a7f6f60b-fadf-4d3e-a838-a1092005f00a" />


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
<img width="1498" height="332" alt="image" src="https://github.com/user-attachments/assets/0cca0286-fc25-4ecc-bc55-b2cccccb7f3e" />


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
<img width="1130" height="335" alt="image" src="https://github.com/user-attachments/assets/ad3159da-2fca-45da-b739-2a1470b18b5d" />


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
<img width="1122" height="407" alt="image" src="https://github.com/user-attachments/assets/bf7c6a88-5b9e-4c72-99a8-d175fcd7e329" />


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
<img width="1425" height="422" alt="image" src="https://github.com/user-attachments/assets/91e106d6-588e-4a22-8178-576c64aa417a" />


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

<img width="1073" height="405" alt="image" src="https://github.com/user-attachments/assets/d23df3c9-057d-4dc4-8c08-5baf58c30117" />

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

<img width="475" height="410" alt="image" src="https://github.com/user-attachments/assets/37152ccd-5bd7-42d7-90bd-f8aeb81ee3e3" />
