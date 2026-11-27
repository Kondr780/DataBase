1\. Хранимые процедуры

1.1. Добавление исполнителя

```sql
CREATE OR REPLACE PROCEDURE add\_artist(

&#x20;   p\_name VARCHAR(50),

&#x20;   p\_formed\_year INT

)

LANGUAGE plpgsql

AS $$

BEGIN

&#x20;   INSERT INTO artist(name, formed\_year)

&#x20;   VALUES (p\_name, p\_formed\_year);

END;

$$;



CALL add\_artist('Linkin Park', 1996);


```


1.2. Обновление длительности песни

```sql

CREATE OR REPLACE PROCEDURE update\_song\_duration(

&#x20;   p\_song\_id INT,

&#x20;   p\_duration INT

)

LANGUAGE plpgsql

AS $$

BEGIN

&#x20;   UPDATE song

&#x20;   SET duration\_sec = p\_duration

&#x20;   WHERE song\_id = p\_song\_id;

END;

$$;



CALL update\_song\_duration(1, 240);

```



1.3. Удаление песни

```sql

CREATE OR REPLACE PROCEDURE delete\_song(

&#x20;   p\_song\_id INT

)

LANGUAGE plpgsql

AS $$

BEGIN

&#x20;   DELETE FROM song

&#x20;   WHERE song\_id = p\_song\_id;

END;

$$;



CALL delete\_song(1);
```




Просмотр всех пользовательских процедур

```sql

SELECT routine\_name

FROM information\_schema.routines

WHERE routine\_type = 'PROCEDURE'

AND routine\_schema = 'public';

```



2\. Хранимые функции

2.1. Получение названия песни по ID


```sql

CREATE OR REPLACE FUNCTION get\_song\_title(

&#x20;   p\_song\_id INT

)

RETURNS TEXT

LANGUAGE plpgsql

AS $$

BEGIN

&#x20;   RETURN (

&#x20;       SELECT title

&#x20;       FROM song

&#x20;       WHERE song\_id = p\_song\_id

&#x20;   );

END;

$$;



SELECT get\_song\_title(1);

```



2.2. Перевод секунд в минуты

```sql

CREATE OR REPLACE FUNCTION seconds\_to\_minutes(

&#x20;   p\_seconds INT

)

RETURNS NUMERIC

LANGUAGE plpgsql

AS $$

BEGIN

&#x20;   RETURN p\_seconds / 60.0;

END;

$$;



SELECT seconds\_to\_minutes(240);


```


2.3. Получение года выпуска альбома

```sql

CREATE OR REPLACE FUNCTION get\_release\_year(

&#x20;   p\_album\_id INT

)

RETURNS INT

LANGUAGE plpgsql

AS $$

BEGIN

&#x20;   RETURN (

&#x20;       SELECT release\_year

&#x20;       FROM album

&#x20;       WHERE album\_id = p\_album\_id

&#x20;   );

END;

$$;



SELECT get\_release\_year(1);


```


3\. Функции с переменными

3.1. Подсчёт количества альбомов исполнителя

```sql

CREATE OR REPLACE FUNCTION count\_albums(

&#x20;   p\_artist\_id INT

)

RETURNS INT

LANGUAGE plpgsql

AS $$

DECLARE

&#x20;   album\_count INT;

BEGIN

&#x20;   SELECT COUNT(\*) INTO album\_count

&#x20;   FROM album

&#x20;   WHERE artist\_id = p\_artist\_id;

&#x20;   RETURN album\_count;

END;

$$;



SELECT count\_albums(1);

```



3.2. Подсчёт общей длительности альбома

```sql

CREATE OR REPLACE FUNCTION album\_duration(

&#x20;   p\_album\_id INT

)

RETURNS BIGINT

LANGUAGE plpgsql

AS $$

DECLARE

&#x20;   total\_duration BIGINT;

BEGIN

&#x20;   SELECT COALESCE(SUM(duration\_sec), 0)

&#x20;   INTO total\_duration

&#x20;   FROM song

&#x20;   WHERE album\_id = p\_album\_id;

&#x20;   RETURN total\_duration;

END;

$$;



SELECT album\_duration(1);

```



3.3. Подсчёт количества жанров песни

```sql

CREATE OR REPLACE FUNCTION count\_song\_genres(

&#x20;   p\_song\_id INT

)

RETURNS INT

LANGUAGE plpgsql

AS $$

DECLARE

&#x20;   genre\_count INT;

BEGIN

&#x20;   SELECT COUNT(\*) INTO genre\_count

&#x20;   FROM song\_genre

&#x20;   WHERE song\_id = p\_song\_id;

&#x20;   RETURN genre\_count;

END;

$$;



SELECT count\_song\_genres(1);


```


Просмотр всех пользовательских функций

```sql

SELECT routine\_name

FROM information\_schema.routines

WHERE routine\_type = 'FUNCTION'

AND routine\_schema = 'public';

```



4\. DO

Подсчёт общего количества песен в базе данных.

```sql

DO $$

DECLARE

&#x20;   song\_count INT;

BEGIN

&#x20;   SELECT COUNT(\*) INTO song\_count

&#x20;   FROM song;

&#x20;   RAISE NOTICE 'Количество песен: %', song\_count;

END;

$$ LANGUAGE plpgsql;


```


5\. IF

Определение того, является ли песня длинной.

```sql

CREATE OR REPLACE FUNCTION is\_long\_song(

&#x20;   p\_duration INT

)

RETURNS BOOLEAN

LANGUAGE plpgsql

AS $$

BEGIN

&#x20;   IF p\_duration > 300 THEN

&#x20;       RETURN TRUE;

&#x20;   ELSE

&#x20;       RETURN FALSE;

&#x20;   END IF;

END;

$$;



SELECT is\_long\_song(350);

```



6\. CASE

Определение категории песни по длительности.

```sql

CREATE OR REPLACE FUNCTION song\_category(

&#x20;   p\_duration INT

)

RETURNS TEXT

LANGUAGE plpgsql

AS $$

BEGIN

&#x20;   CASE

&#x20;       WHEN p\_duration < 180 THEN

&#x20;           RETURN 'Короткая';

&#x20;       WHEN p\_duration <= 300 THEN

&#x20;           RETURN 'Средняя';

&#x20;       ELSE

&#x20;           RETURN 'Длинная';

&#x20;   END CASE;

END;

$$;



SELECT song\_category(240);

```



7\. WHILE

Добавление нескольких тестовых исполнителей.

```sql

CREATE OR REPLACE PROCEDURE add\_test\_artists(

&#x20;   p\_count INT

)

LANGUAGE plpgsql

AS $$

DECLARE

&#x20;   i INT := 1;

BEGIN

&#x20;   WHILE i <= p\_count LOOP

&#x20;       INSERT INTO artist(name, formed\_year)

&#x20;       VALUES ('Artist ' || i, 2020);



&#x20;       i := i + 1;

&#x20;   END LOOP;

END;

$$;



CALL add\_test\_artists(5);

```



8\. Блок EXCEPTION

Обработка ошибки при добавлении уже существующего жанра.

```sql

CREATE OR REPLACE PROCEDURE add\_genre(

&#x20;   p\_name VARCHAR(50)

)

LANGUAGE plpgsql

AS $$

BEGIN

&#x20;   INSERT INTO genre(name)

&#x20;   VALUES (p\_name);



EXCEPTION

&#x20;   WHEN unique\_violation THEN

&#x20;       RAISE NOTICE 'Такой жанр уже существует';

END;

$$;



CALL add\_genre('Rock');

CALL add\_genre('Rock');


```


Здесь используется ограничение UNIQUE, которое уже есть в твоей таблице genre.

9\. Оператор RAISE

Проверка существования исполнителя по ID.

```sql

CREATE OR REPLACE PROCEDURE check\_artist(

&#x20;   p\_artist\_id INT

)

LANGUAGE plpgsql

AS $$

BEGIN

&#x20;   IF NOT EXISTS (

&#x20;       SELECT 1

&#x20;       FROM artist

&#x20;       WHERE artist\_id = p\_artist\_id

&#x20;   ) THEN

&#x20;       RAISE EXCEPTION 'Исполнитель не найден';

&#x20;   ELSE

&#x20;       RAISE NOTICE 'Исполнитель найден';

&#x20;   END IF;

END;

$$;



CALL check\_artist(1);
```
