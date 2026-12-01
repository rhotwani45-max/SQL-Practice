# SQL-Practice

-- Q1: List the last four Pixar movies released, most recent first
SELECT title, year
FROM movies
ORDER BY year DESC
LIMIT 4;

-- Q2: List the next five Pixar movies sorted alphabetically
SELECT title
FROM movies
ORDER BY title ASC
LIMIT 5 OFFSET 5;

-- Q3: List all buildings that have employees
SELECT DISTINCT b.building_name, b.capacity
FROM buildings AS b
INNER JOIN employees AS e
    ON b.building_name = e.building;
