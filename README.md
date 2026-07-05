# SQLBolt Solutions

<p align="center">
  <img src="https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Course-SQLBolt-success" alt="SQLBolt">
  <img src="https://img.shields.io/badge/Completed-26%20Jun%202026%20--%2030%20Jun%202026-brightgreen" alt="Completed">
</p>

My PostgreSQL-compatible solutions to all 18 SQLBolt lessons covering SQL fundamentals, joins, aggregations, DDL, and DML operations.

* 📅 **Completed:** 26 June 2026 – 30 June 2026
* 📚 **Course:** https://sqlbolt.com/

---

## Lessons

| #  | Lesson                              | SQLBolt                                                               | Solutions                                            |
| -- | ----------------------------------- | --------------------------------------------------------------------- | ---------------------------------------------------- |
| 1  | SELECT Queries 101                  | [🔗](https://sqlbolt.com/lesson/select_queries_introduction)          | [📄](#lesson-1--select-queries-101-)                  |
| 2  | Queries With Constraints (Pt. 1)    | [🔗](https://sqlbolt.com/lesson/select_queries_with_constraints)      | [📄](#lesson-2--queries-with-constraints-pt-1-)       |
| 3  | Queries With Constraints (Pt. 2)    | [🔗](https://sqlbolt.com/lesson/select_queries_with_constraints_pt_2) | [📄](#lesson-3--queries-with-constraints-pt-2-)       |
| 4  | Filtering and Sorting Query Results | [🔗](https://sqlbolt.com/lesson/filtering_sorting_query_results)      | [📄](#lesson-4--filtering-and-sorting-query-results-) |
| 5  | Simple SELECT Queries               | [🔗](https://sqlbolt.com/lesson/select_queries_review)                | [📄](#lesson-5--simple-select-queries-)               |
| 6  | Multi-table Queries With JOINs      | [🔗](https://sqlbolt.com/lesson/select_queries_with_joins)            | [📄](#lesson-6--multi-table-queries-with-joins-)      |
| 7  | OUTER JOINs                         | [🔗](https://sqlbolt.com/lesson/select_queries_with_outer_joins)      | [📄](#lesson-7--outer-joins-)                         |
| 8  | A Short Note on NULLs               | [🔗](https://sqlbolt.com/lesson/select_queries_with_nulls)            | [📄](#lesson-8--a-short-note-on-nulls-)               |
| 9  | Queries With Expressions            | [🔗](https://sqlbolt.com/lesson/select_queries_with_expressions)      | [📄](#lesson-9--queries-with-expressions-)            |
| 10 | Queries With Aggregates (Pt. 1)     | [🔗](https://sqlbolt.com/lesson/select_queries_with_aggregates)       | [📄](#lesson-10--queries-with-aggregates-pt-1-)       |
| 11 | Queries With Aggregates (Pt. 2)     | [🔗](https://sqlbolt.com/lesson/select_queries_with_aggregates_pt_2)  | [📄](#lesson-11--queries-with-aggregates-pt-2-)       |
| 12 | Order of Execution of a Query       | [🔗](https://sqlbolt.com/lesson/select_queries_order_of_execution)    | [📄](#lesson-12--order-of-execution-of-a-query-)      |
| 13 | Inserting Rows                      | [🔗](https://sqlbolt.com/lesson/inserting_rows)                       | [📄](#lesson-13--inserting-rows-)                     |
| 14 | Updating Rows                       | [🔗](https://sqlbolt.com/lesson/updating_rows)                        | [📄](#lesson-14--updating-rows-)                      |
| 15 | Deleting Rows                       | [🔗](https://sqlbolt.com/lesson/deleting_rows)                        | [📄](#lesson-15--deleting-rows-)                      |
| 16 | Creating Tables                     | [🔗](https://sqlbolt.com/lesson/creating_tables)                      | [📄](#lesson-16--creating-tables-)                    |
| 17 | Altering Tables                     | [🔗](https://sqlbolt.com/lesson/altering_tables)                      | [📄](#lesson-17--altering-tables-)                    |
| 18 | Dropping Tables                     | [🔗](https://sqlbolt.com/lesson/dropping_tables)                      | [📄](#lesson-18--dropping-tables-)                    |

---

## Lesson 1 – SELECT Queries 101 [🔗](https://sqlbolt.com/lesson/select_queries_introduction)

**Q1. Find the title of each film.**

```sql
SELECT title
FROM movies;
```

**Q2. Find the director of each film.**

```sql
SELECT director
FROM movies;
```

**Q3. Find the title and director of each film.**

```sql
SELECT title, director
FROM movies;
```

**Q4. Find the title and year of each film.**

```sql
SELECT title, year
FROM movies;
```

**Q5. Find all the information about each film.**

```sql
SELECT *
FROM movies;
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 2 – Queries With Constraints (Pt. 1) [🔗](https://sqlbolt.com/lesson/select_queries_with_constraints)

**Q1. Find the movie with a row id of 6.**

```sql
SELECT *
FROM movies
WHERE id = 6;
```

**Q2. Find the movies released in the years between 2000 and 2010.**

```sql
SELECT *
FROM movies
WHERE year BETWEEN 2000 AND 2010;
```

**Q3. Find the movies not released in the years between 2000 and 2010.**

```sql
SELECT *
FROM movies
WHERE year NOT BETWEEN 2000 AND 2010;
```

**Q4. Find the first 5 Pixar movies and their release year.**

```sql
SELECT title, year
FROM movies
LIMIT 5;
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 3 – Queries With Constraints (Pt. 2) [🔗](https://sqlbolt.com/lesson/select_queries_with_constraints_pt_2)

**Q1. Find all the Toy Story movies.**

```sql
SELECT *
FROM movies
WHERE title LIKE 'Toy Story%';
```

**Q2. Find all the movies directed by John Lasseter.**

```sql
SELECT *
FROM movies
WHERE director = 'John Lasseter';
```

**Q3. Find all the movies (and director) not directed by John Lasseter.**

```sql
SELECT title, director
FROM movies
WHERE director != 'John Lasseter';
```

**Q4. Find all the WALL-\* movies.**

```sql
SELECT *
FROM movies
WHERE title LIKE 'WALL-%';
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 4 – Filtering and Sorting Query Results [🔗](https://sqlbolt.com/lesson/filtering_sorting_query_results)

**Q1. List all directors of Pixar movies (alphabetically), without duplicates.**

```sql
SELECT DISTINCT director
FROM movies
ORDER BY director;
```

**Q2. List the last four Pixar movies released (ordered from most recent to least).**

```sql
SELECT *
FROM movies
ORDER BY year DESC
LIMIT 4;
```

**Q3. List the first five Pixar movies sorted alphabetically.**

```sql
SELECT *
FROM movies
ORDER BY title
LIMIT 5;
```

**Q4. List the next five Pixar movies sorted alphabetically.**

```sql
SELECT *
FROM movies
ORDER BY title
LIMIT 5 OFFSET 5;
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 5 – Simple SELECT Queries [🔗](https://sqlbolt.com/lesson/select_queries_review)

**Q1. List all the Canadian cities and their populations.**

```sql
SELECT city, population
FROM north_american_cities
WHERE country = 'Canada';
```

**Q2. Order all the cities in the United States by their latitude from north to south.**

```sql
SELECT city
FROM north_american_cities
WHERE country = 'United States'
ORDER BY latitude DESC;
```

**Q3. List all the cities west of Chicago, ordered from west to east.**

```sql
SELECT city
FROM north_american_cities
WHERE longitude < -87.629798
ORDER BY longitude;
```

**Q4. List the two largest cities in Mexico (by population).**

```sql
SELECT city
FROM north_american_cities
WHERE country = 'Mexico'
ORDER BY population DESC
LIMIT 2;
```

**Q5. List the third and fourth largest cities (by population) in the United States and their population.**

```sql
SELECT city, population
FROM north_american_cities
WHERE country = 'United States'
ORDER BY population DESC
LIMIT 2 OFFSET 2;
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 6 – Multi-table Queries With JOINs [🔗](https://sqlbolt.com/lesson/select_queries_with_joins)

**Q1. Find the domestic and international sales for each movie.**

```sql
SELECT title, domestic_sales, international_sales
FROM movies
INNER JOIN boxoffice
ON movies.id = boxoffice.movie_id;
```

**Q2. Show the sales numbers for each movie that did better internationally rather than domestically.**

```sql
SELECT *
FROM movies
INNER JOIN boxoffice
ON movies.id = boxoffice.movie_id
WHERE domestic_sales < international_sales;
```

**Q3. List all the movies by their ratings in descending order.**

```sql
SELECT title, rating
FROM movies
INNER JOIN boxoffice
ON movies.id = boxoffice.movie_id
ORDER BY rating DESC;
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 7 – OUTER JOINs [🔗](https://sqlbolt.com/lesson/select_queries_with_outer_joins)

**Q1. Find the list of all buildings that have employees.**

```sql
SELECT DISTINCT buildings.building_name
FROM buildings
JOIN employees ON buildings.building_name = employees.building;
```

**Q2. Find the list of all buildings and their capacity.**

```sql
SELECT *
FROM buildings;
```

**Q3. List all buildings and the distinct employee roles in each building (including empty buildings).**

```sql
SELECT DISTINCT building_name, role
FROM buildings
LEFT JOIN employees
ON buildings.building_name = employees.building;
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 8 – A Short Note on NULLs [🔗](https://sqlbolt.com/lesson/select_queries_with_nulls)

**Q1. Find the name and role of all employees who have not been assigned to a building.**

```sql
SELECT name, role
FROM employees
WHERE building IS NULL;
```

**Q2. Find the names of the buildings that hold no employees.**

```sql
SELECT building_name
FROM buildings
LEFT JOIN employees
ON buildings.building_name = employees.building
WHERE building IS NULL;
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 9 – Queries With Expressions [🔗](https://sqlbolt.com/lesson/select_queries_with_expressions)

**Q1. List all movies and their combined sales in millions of dollars.**

```sql
SELECT title,
       (domestic_sales + international_sales) / 1000000 AS total_sales
FROM movies
INNER JOIN boxoffice
ON movies.id = boxoffice.movie_id;
```

**Q2. List all movies and their ratings in percent.**

```sql
SELECT title,
       rating * 10 AS rating_percentage
FROM movies
JOIN boxoffice
ON movies.id = boxoffice.movie_id;
```

**Q3. List all movies that were released on even number years.**

```sql
SELECT *
FROM movies
JOIN boxoffice
ON movies.id = boxoffice.movie_id
WHERE year % 2 = 0;
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 10 – Queries With Aggregates (Pt. 1) [🔗](https://sqlbolt.com/lesson/select_queries_with_aggregates)

**Q1. Find the longest time that an employee has been at the studio.**

```sql
SELECT MAX(years_employed)
FROM employees;
```

**Q2. For each role, find the average number of years employed by employees in that role.**

```sql
SELECT role,
       AVG(years_employed) AS avg_employment_per_role
FROM employees
GROUP BY role;
```

**Q3. Find the total number of employee years worked in each building.**

```sql
SELECT building,
       SUM(years_employed)
FROM employees
GROUP BY building;
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 11 – Queries With Aggregates (Pt. 2) [🔗](https://sqlbolt.com/lesson/select_queries_with_aggregates_pt_2)

**Q1. Find the number of Artists in the studio (without a HAVING clause).**

```sql
SELECT COUNT(*)
FROM employees
WHERE role = 'Artist';
```

**Q2. Find the number of Employees of each role in the studio.**

```sql
SELECT role,
       COUNT(*)
FROM employees
GROUP BY role;
```

**Q3. Find the total number of years employed by all Engineers.**

```sql
SELECT SUM(years_employed) AS total_engineer_employed_years
FROM employees
GROUP BY role
HAVING role = 'Engineer';
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 12 – Order of Execution of a Query [🔗](https://sqlbolt.com/lesson/select_queries_order_of_execution)

**Q1. Find the number of movies each director has directed.**

```sql
SELECT director,
       COUNT(*) AS total_directed_movies
FROM movies
GROUP BY director;
```

**Q2. Find the total domestic and international sales that can be attributed to each director.**

```sql
SELECT director,
       SUM(domestic_sales + international_sales) AS total_sales
FROM movies AS m
JOIN boxoffice AS b
ON m.id = b.movie_id
GROUP BY director;
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 13 – Inserting Rows [🔗](https://sqlbolt.com/lesson/inserting_rows)

**Q1. Add the studio's new production, Toy Story 4, to the list of movies (you can use any director).**

```sql
INSERT INTO movies
(title, director, year, length_minutes)
VALUES ('Toy Story 4', 'Shubham', 2026, 109);
```

**Q2. Toy Story 4 has been released to critical acclaim! It had a rating of 8.7, and made 340 million domestically and 270 million internationally. Add the record to the BoxOffice table.**

```sql
INSERT INTO boxoffice
(movie_id, rating, domestic_sales, international_sales)
VALUES (
    (SELECT id FROM movies WHERE title = 'Toy Story 4'),
    8.7,
    340000000,
    270000000
);
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 14 – Updating Rows [🔗](https://sqlbolt.com/lesson/updating_rows)

**Q1. The director for A Bug's Life is incorrect; it was actually directed by John Lasseter.**

```sql
UPDATE movies
SET director = 'John Lasseter'
WHERE title = 'A Bug''s Life';
```

**Q2. The year that Toy Story 2 was released is incorrect; it was actually released in 1999.**

```sql
UPDATE movies
SET year = 1999
WHERE title = 'Toy Story 2';
```

**Q3. Both the title and director for Toy Story 8 are incorrect! The title should be "Toy Story 3" and it was directed by Lee Unkrich.**

```sql
UPDATE movies
SET title = 'Toy Story 3',
    director = 'Lee Unkrich'
WHERE title = 'Toy Story 8';
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 15 – Deleting Rows [🔗](https://sqlbolt.com/lesson/deleting_rows)

**Q1. This database is getting too big, let's remove all movies that were released before 2005.**

```sql
DELETE FROM movies
WHERE year < 2005;
```

**Q2. Andrew Stanton has also left the studio, so please remove all movies directed by him.**

```sql
DELETE FROM movies
WHERE director = 'Andrew Stanton';
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 16 – Creating Tables [🔗](https://sqlbolt.com/lesson/creating_tables)

**Q1. Create a new table named Database with columns: Name (string), Version (float), Download_count (integer).**

```sql
CREATE TABLE IF NOT EXISTS database (
    id INTEGER PRIMARY KEY,
    name TEXT,
    version NUMERIC,
    download_count INTEGER
);
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 17 – Altering Tables [🔗](https://sqlbolt.com/lesson/altering_tables)

**Q1. Add a column named Aspect_ratio with a FLOAT data type to store the aspect ratio each movie was released in.**

```sql
ALTER TABLE movies
ADD aspect_ratio FLOAT;
```

**Q2. Add another column named Language with a TEXT data type to store the language the movie was released in, with a default of English.**

```sql
ALTER TABLE movies
ADD language TEXT DEFAULT 'English';
```

[⬆️ Back to Lessons](#lessons)

---

## Lesson 18 – Dropping Tables [🔗](https://sqlbolt.com/lesson/dropping_tables)

**Q1. Remove the Movies table.**

```sql
DROP TABLE IF EXISTS movies;
```

**Q2. Drop the BoxOffice table as well.**

```sql
DROP TABLE IF EXISTS boxoffice;
```

[⬆️ Back to Lessons](#lessons)