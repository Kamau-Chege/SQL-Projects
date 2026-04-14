# My SQL Journey: DDL, DML, Filtering, and Data Transformation

## Introduction

This week I was introduced to SQL by building a school database called
nairobi_academy from scratch. The assignment covered everything from
creating tables to querying and transforming data. Here is a summary
of what I learned and how I applied it.

---

## DDL vs DML — What's the Difference?

**DDL (Data Definition Language)** is used to define and modify the
structure of a database. The commands I used were:

- `CREATE` — to create the schema and the three tables: students,
  subjects, and exam_results
- `ALTER` — to add, rename, and drop columns
- `DROP` (via ALTER) — to remove the phone_number column after it
  was no longer needed

**DML (Data Manipulation Language)** is used to work with the actual
data inside those tables. The commands I used were:

- `INSERT` — to populate all three tables with 10 rows each
- `UPDATE` — to correct Esther's city and fix an incorrect mark
- `DELETE` — to remove a cancelled exam result

The key difference is that DDL changes the shape of the database,
while DML changes the content inside it.

---

## Filtering with WHERE

The `WHERE` clause is used to narrow down query results to only the
rows that meet a condition. I used several operators:

- `=` to match exact values, e.g. finding all female students
- `>= ` to find marks above a threshold
- `AND` / `OR` to combine multiple conditions
- `BETWEEN` to find marks or dates within a range (inclusive)
- `IN` / `NOT IN` to match against a list of values, e.g. students
  from specific cities or outside certain classes
- `LIKE` to search for patterns in text — `'A%'` matches names
  starting with A, and `'%Studies%'` matches any subject containing
  the word Studies

---

## CASE WHEN — Transforming Data

`CASE WHEN` works like an if/else statement inside a SQL query. It
lets you create a new column based on conditions in existing data.
I used it in two ways:

1. To label exam results as Distinction, Merit, Pass, or Fail based
   on the marks column
2. To classify students as Senior or Junior based on their class

The syntax always ends with `END` and the new column is named using
`AS`. For example:

```sql
CASE
    WHEN marks >= 80 THEN 'Distinction'
    WHEN marks >= 60 THEN 'Merit'
    WHEN marks >= 40 THEN 'Pass'
    ELSE 'Fail'
END AS performance
```

---

## Challenges and Reflections

The two things I found most challenging this week were **LIKE** and
**CASE WHEN**.

With `LIKE`, the tricky part was remembering where to place the `%`
wildcard. `'A%'` means starts with A, `'%Studies%'` means contains
the word Studies, and `'%a'` would mean ends with a. Getting the
placement wrong returns no results, which can be confusing at first.

With `CASE WHEN`, the challenge was the ordering of conditions. SQL
evaluates each WHEN from top to bottom and stops at the first match.
This means if you put `marks >= 40` before `marks >= 80`, everything
above 40 would be labelled Pass and the Distinction and Merit
branches would never be reached. The conditions must go from highest
to lowest. I also kept forgetting to close the block with `END`.

Overall this assignment gave me a solid foundation in SQL. Building
the database from scratch — rather than querying one that already
existed — made it much easier to understand how the pieces fit
together.