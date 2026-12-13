# SQL Problems Conquered

My solved SQL problems, with question summaries, approaches, queries and runtimes.

## Index

1. [Recyclable and Low Fat Products](#1-recyclable-and-low-fat-products)
2. [Find Customer Referee](#2-find-customer-referee)
3. [Big Countries](#3-big-countries)
4. [Article Views I](#4-article-views-i)
5. [Invalid Tweets](#5-invalid-tweets)

---

## 1. Recyclable and Low Fat Products

**Problem:** [Recyclable and Low Fat Products - LeetCode](https://leetcode.com/problems/recyclable-and-low-fat-products/description/)

**Difficulty:** Easy

### Question

Table: `Products`

```text
+-------------+---------+
| Column Name | Type    |
+-------------+---------+
| product_id  | int     |
| low_fats    | enum    |
| recyclable  | enum    |
+-------------+---------+
```

`product_id` is the primary key (column with unique values) for this table.

`low_fats` is an ENUM (category) of type `('Y', 'N')` where `'Y'` means this product is low fat and `'N'` means it is not.

`recyclable` is an ENUM (category) of types `('Y', 'N')` where `'Y'` means this product is recyclable and `'N'` means it is not.

Write a solution to find the ids of products that are both low fat and recyclable.

Return the result table in **any order**.

The result format is in the following example.

**Example 1:**

```text
Input:
Products table:
+-------------+----------+------------+
| product_id  | low_fats | recyclable |
+-------------+----------+------------+
| 0           | Y        | N          |
| 1           | Y        | Y          |
| 2           | N        | Y          |
| 3           | Y        | Y          |
| 4           | N        | N          |
+-------------+----------+------------+
Output:
+-------------+
| product_id  |
+-------------+
| 1           |
| 3           |
+-------------+
Explanation: Only products 1 and 3 are both low fat and recyclable.
```

### Approach

Select `product_id` from `products`. Use `WHERE` to filter rows and `AND`
to require both `low_fats` and `recyclable` to equal `'Y'`.

### MySQL answer

```sql
# Write your MySQL query statement below
select product_id
from products
where low_fats = 'Y' and recyclable = 'Y'
```

### Submission runtime

**267 ms** - recorded from the solved LeetCode submission.
This is measured execution time, not asymptotic time complexity.

[Back to index](#index)

---

## 2. Find Customer Referee

**Problem:** [584. Find Customer Referee - LeetCode](https://leetcode.com/problems/find-customer-referee/description/)

**Difficulty:** 🟢 Easy

### Question

Table: `Customer`

| Column | Type | Meaning |
| :--- | :--- | :--- |
| `id` | `int` | Customer ID (primary key) |
| `name` | `varchar` | Customer name |
| `referee_id` | `int` | ID of the customer who referred them, or `NULL` if nobody did |

Return the names of customers who were not referred by customer `2`, including
customers with no referrer. The output contains only `name`, and rows can appear
in any order.

**Example 1:**

```text
Input:
Customer table:
+----+------+------------+
| id | name | referee_id |
+----+------+------------+
| 1  | Will | NULL       |
| 2  | Jane | NULL       |
| 3  | Alex | 2          |
| 4  | Bill | NULL       |
| 5  | Zack | 1          |
| 6  | Mark | 2          |
+----+------+------------+

Output:
+------+
| name |
+------+
| Will |
| Jane |
| Bill |
| Zack |
+------+
```

Will, Jane and Bill have no referrer. Zack was referred by customer `1`.
Alex and Mark were referred by customer `2`, so they are excluded.

### Approach

Select `name` and filter on `referee_id`, not on the customer's own `id`.
`referee_id != 2` keeps customers with a different referrer. The `OR referee_id IS NULL`
condition also keeps customers with no referrer.

### PostgreSQL answer

```sql
-- Write your PostgreSQL query statement below
select name
from customer
where referee_id != 2 or referee_id is null
-- We can also use referee_id not in (2, other values if asked in question)
```

### Concepts learnt

- **`NULL`** represents a missing or unknown value, not zero or an empty string.
  If `referee_id` is `NULL`, then `referee_id != 2` evaluates to `UNKNOWN`.
  `WHERE` keeps only rows where its condition is `TRUE`.
- **`IS NULL`** checks for a missing value. Use `referee_id IS NULL`, not
  `referee_id = NULL`, to find customers with no referrer.
- **`IS NOT NULL`** checks that a value is present. `referee_id IS NOT NULL`
  finds customers with a referrer regardless of who referred them.
- **`NOT IN (value1, value2, ...)`** excludes multiple values. For example,
  `referee_id NOT IN (2, 5)` keeps customers referred by someone other than `2` or `5`.
  Add `OR referee_id IS NULL` if customers without a referrer should also count.
  Avoid putting `NULL` in the exclusion list: `1 NOT IN (2, NULL)` evaluates to
  `UNKNOWN`, not `TRUE`.

### Submission runtime

**268 ms** - recorded from the LeetCode PostgreSQL submission.

[Back to index](#index)

---

## 3. Big Countries

**Problem:** [595. Big Countries - LeetCode](https://leetcode.com/problems/big-countries/)

**Difficulty:** 🟢 Easy

### Question

Table: `World`

| Column | Type | Meaning |
| :--- | :--- | :--- |
| `name` | `varchar` | Country name (primary key) |
| `continent` | `varchar` | Country's continent |
| `area` | `int` | Area in square kilometers |
| `population` | `int` | Number of people |
| `gdp` | `bigint` | Gross domestic product |

Return `name`, `population`, and `area` for each country with an area of at least
3,000,000 square kilometers or a population of at least 25,000,000. Either
condition is enough. The rows can appear in any order.

**Example 1:**

```text
Input:
World table:
+-------------+-----------+---------+------------+--------------+
| name        | continent | area    | population | gdp          |
+-------------+-----------+---------+------------+--------------+
| Afghanistan | Asia      | 652230  | 25500100   | 20343000000  |
| Albania     | Europe    | 28748   | 2831741    | 12960000000  |
| Algeria     | Africa    | 2381741 | 37100000   | 188681000000 |
| Andorra     | Europe    | 468     | 78115      | 3712000000   |
| Angola      | Africa    | 1246700 | 20609294   | 100990000000 |
+-------------+-----------+---------+------------+--------------+

Output:
+-------------+------------+---------+
| name        | population | area    |
+-------------+------------+---------+
| Afghanistan | 25500100   | 652230  |
| Algeria     | 37100000   | 2381741 |
+-------------+------------+---------+
```

Afghanistan and Algeria both meet the population threshold, even though
neither meets the area threshold.

### Approach

Use `WHERE` with `OR` to keep countries that meet either threshold, or both.
Use `>=` so countries exactly at either cutoff are included.

### PostgreSQL answer

```sql
-- Write your PostgreSQL query statement below
select name, population, area
from world
where area >= 3000000 or population >= 25000000;
```

### Submission runtime

**278 ms** - recorded from the LeetCode PostgreSQL submission.

[Back to index](#index)

---

## 4. Article Views I

**Problem:** [1148. Article Views I - LeetCode](https://leetcode.com/problems/article-views-i/)

**Difficulty:** 🟢 Easy

### Question

Table: `Views`

```text
+---------------+---------+
| Column Name   | Type    |
+---------------+---------+
| article_id    | int     |
| author_id     | int     |
| viewer_id     | int     |
| view_date     | date    |
+---------------+---------+
```

There is no primary key (column with unique values) for this table, the table may have duplicate rows.
Each row of this table indicates that some viewer viewed an article (written by some author) on some date.
Note that equal `author_id` and `viewer_id` indicate the same person.

Write a solution to find all the authors that viewed at least one of their own articles.

Return the result table sorted by `id` in ascending order.

The result format is in the following example.

**Example 1:**

```text
Input:
Views table:
+------------+-----------+-----------+------------+
| article_id | author_id | viewer_id | view_date  |
+------------+-----------+-----------+------------+
| 1          | 3         | 5         | 2019-08-01 |
| 1          | 3         | 6         | 2019-08-02 |
| 2          | 7         | 7         | 2019-08-01 |
| 2          | 7         | 6         | 2019-08-02 |
| 4          | 7         | 1         | 2019-07-22 |
| 3          | 4         | 4         | 2019-07-21 |
| 3          | 4         | 4         | 2019-07-21 |
+------------+-----------+-----------+------------+

Output:
+------+
| id   |
+------+
| 4    |
| 7    |
+------+
```

### Approach

Filter for `author_id = viewer_id` to find authors viewing their own articles.
Select distinct author IDs so each author appears once, rename the output column
to `id`, and sort it in ascending order.

### SQL answer

```sql
select distinct author_id as id
from Views
where author_id = viewer_id
order by id
```

### Concepts learnt

**`DISTINCT` - remove duplicate result rows**

Syntax:

```sql
SELECT DISTINCT column_name
FROM table_name;
```

In this problem, `SELECT DISTINCT author_id` returns each qualifying author once.
Author `4` has two matching rows in the example but appears only once in the output.
`DISTINCT` does not delete rows from the source table or guarantee sorted output.

When selecting multiple columns, it removes duplicate combinations of those columns,
not duplicates from each column independently:

```sql
SELECT DISTINCT author_id, article_id
FROM Views;
```

This returns unique author/article pairs; one author may still appear in several pairs.

**`AS` - give a column or table an alias**

Column alias syntax:

```sql
SELECT column_name AS alias_name
FROM table_name;
```

Here, `author_id AS id` names the result column `id` to match the required output.
It does not rename the column in the stored table. The output alias can also be used
in `ORDER BY id`.

Table alias example:

```sql
SELECT v.author_id AS id
FROM Views AS v
WHERE v.author_id = v.viewer_id;
```

`v` is a temporary shorthand for `Views` within this query. This example demonstrates
aliases only; the complete solution above also removes duplicates and sorts the result.

**`ORDER BY` - sort the result**

`ORDER BY id` uses ascending order by default; `ORDER BY id ASC` makes it explicit.
It is needed here because `DISTINCT` alone does not guarantee order.

### Submission runtime

**318 ms** - recorded from the LeetCode submission.

[Back to index](#index)

---

## 5. Invalid Tweets

**Problem:** [Invalid Tweets - LeetCode](https://leetcode.com/problems/invalid-tweets/)

**Difficulty:** 🟢 Easy

### Question

Table: `Tweets`

```text
+----------------+---------+
| Column Name    | Type    |
+----------------+---------+
| tweet_id       | int     |
| content        | varchar |
+----------------+---------+
```

`tweet_id` is the primary key (column with unique values) for this table.
`content` consists of alphanumeric characters, `'!'`, or `' '` and no other special characters.
This table contains all the tweets in a social media app.

Write a solution to find the IDs of the invalid tweets. The tweet is invalid if the
number of characters used in the content of the tweet is **strictly greater** than `15`.

Return the result table in **any order**.

The result format is in the following example.

**Example 1:**

```text
Input:
Tweets table:
+----------+-----------------------------------+
| tweet_id | content                           |
+----------+-----------------------------------+
| 1        | Let us Code                       |
| 2        | More than fifteen chars are here! |
+----------+-----------------------------------+

Output:
+----------+
| tweet_id |
+----------+
| 2        |
+----------+
Explanation:
Tweet 1 has length = 11. It is a valid tweet.
Tweet 2 has length = 33. It is an invalid tweet.
```

### Approach

Use `LENGTH(content)` to count characters in each tweet, then keep rows whose length
is greater than `15`. A tweet with exactly `15` characters is valid, so use `>`,
not `>=`. Return only `tweet_id`.

### PostgreSQL answer

```sql
-- Write your PostgreSQL query statement below
select tweet_id
from Tweets
where length(content) > 15
```

### Concepts learnt

**`LENGTH` - measure a string**

Syntax:

```sql
SELECT LENGTH(column_name) AS character_count
FROM table_name;
```

In PostgreSQL, `LENGTH(text)` counts characters, including spaces and punctuation.
`LENGTH('Let us Code')` is `11`, `LENGTH('')` is `0`, and `LENGTH(NULL)` is `NULL`.
The function computes a value for each row; it does not combine rows.

PostgreSQL also supports `CHAR_LENGTH(text)` for character counts and
`OCTET_LENGTH(text)` for byte counts. In MySQL, `LENGTH(text)` counts **bytes**,
so use `CHAR_LENGTH(text)` when you specifically need characters.
This distinction matters for multibyte text.

**Aggregate functions - summarize multiple rows**

| Function | Syntax example | Meaning |
| :--- | :--- | :--- |
| `SUM` | `SUM(LENGTH(content))` | Total character count across tweets |
| `AVG` | `AVG(LENGTH(content))` | Average character count; the SQL function is `AVG`, not `AVERAGE` |
| `MIN` | `MIN(LENGTH(content))` | Shortest tweet length |
| `MAX` | `MAX(LENGTH(content))` | Longest tweet length |
| `COUNT(*)` | `COUNT(*)` | Number of rows, including rows with `NULL` content |
| `COUNT(column)` | `COUNT(content)` | Number of rows where `content` is not `NULL` |
| `COUNT(DISTINCT column)` | `COUNT(DISTINCT content)` | Number of unique, non-`NULL` content values |

Example syntax using this problem's table:

```sql
SELECT
    COUNT(*) AS tweet_count,
    SUM(LENGTH(content)) AS total_characters,
    AVG(LENGTH(content)) AS average_length,
    MIN(LENGTH(content)) AS shortest_length,
    MAX(LENGTH(content)) AS longest_length
FROM Tweets;
```

For the example input, this returns `2` tweets, `44` total characters, an average
length of `22`, a shortest length of `11`, and a longest length of `33`.

`SUM`, `AVG`, `MIN`, and `MAX` ignore `NULL` inputs. If there are no non-`NULL`
inputs, they return `NULL`; `COUNT` returns `0` when there is nothing to count.
In particular, `AVG` does not treat missing values as zero.

Without `GROUP BY`, the aggregate query above produces one summary row.
Use `GROUP BY` for one summary per group, `WHERE` to filter rows before aggregation,
and `HAVING` to filter groups after aggregation. These are useful for summary
questions, but no aggregation is needed to solve Invalid Tweets.

### Submission runtime

**323 ms** - recorded from the LeetCode PostgreSQL submission.

[Back to index](#index)
