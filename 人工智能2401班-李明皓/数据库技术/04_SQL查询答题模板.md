# 04_SQL查询答题模板

> 对应第四大题：SQL 查询语句，共 30 分，通常 3 个 SQL 查询，每题约 10 分。
> 目标：考试时根据英文题干，快速判断题型，并直接套模板写出 SQL。

------

## 解题模板

1. 先看题目要求输出什么，确定 `SELECT`。
2. 再看输出字段来自哪张表，确定 `FROM`。
3. 如果有普通筛选条件，写 `WHERE`。
4. 如果有 `total number / average / maximum / minimum`，写聚合函数。
5. 如果有 `for each ... respectively`，写 `GROUP BY`。
6. 如果输出字段来自多张表，写 `JOIN ... ON ...` 或 `FROM A, B WHERE ...`。
7. 如果有“平均值、最大值、属于某集合、至少存在一个”，考虑子查询。

考场草稿格式：

```text
1. 输出字段：
2. 涉及表：
3. 连接条件：
4. WHERE 普通条件：
5. 聚合函数：
6. GROUP BY 字段：
7. HAVING / ORDER BY：
```

------

## SQL 总结构速查

### 通用语法顺序

```sql
SELECT 输出字段, 聚合函数
FROM 表名 / 多表连接
WHERE 行级筛选条件
GROUP BY 分组字段
HAVING 分组后筛选条件
ORDER BY 排序字段;
```

### 理解顺序

```text
1. FROM：先确定数据来自哪些表。
2. JOIN / ON：如果多表，先连接相关记录。
3. WHERE：筛选原始行。
4. GROUP BY：按字段分组。
5. HAVING：筛选分组后的结果。
6. SELECT：输出字段或聚合结果。
7. ORDER BY：最后排序。
```

### 最常用语句骨架

```sql
SELECT ...
FROM ...
WHERE ...
GROUP BY ...
HAVING ...
ORDER BY ...;
```

不是每题都需要全部部分。简单题通常只需要：

```sql
SELECT ...
FROM ...
WHERE ...;
```

------

## 1. 简单查询模板

> 对应第四大题中最基础的 `SELECT ... FROM ... WHERE ...` 查询。

### 使用场景

题干出现：

```text
Find out the names of ...
Find out the titles of ...
whose age is greater than ...
whose category is ...
with title containing ...
```

### 基本模板

```sql
SELECT 字段1, 字段2
FROM 表名
WHERE 普通条件;
```

### 条件写法速查

| 条件类型     | SQL 写法              | 示例                        |
| ------------ | --------------------- | --------------------------- |
| 数字比较     | 不加引号              | `age > 40`                  |
| 字符串相等   | 英文单引号            | `gender = 'F'`              |
| 日期比较     | 英文单引号            | `startdate >= '2026-03-01'` |
| 包含关键词   | `LIKE '%关键词%'`     | `title LIKE '%education%'`  |
| 范围         | `BETWEEN ... AND ...` | `age BETWEEN 40 AND 60`     |
| 属于固定集合 | `IN (...)`            | `ASname IN ('S1', 'S2')`    |
| 不等于       | `<>` 或 `!=`          | `gender <> 'M'`             |

### 例

题目：

```text
Find out the names of the deputies who are older than 40.
```

答案：

```sql
SELECT name
FROM Deputy
WHERE age > 40;
```

------

## 2. 筛选后整体聚合模板

> 特点：有聚合函数，但没有 `for each`，通常不写 `GROUP BY`。
> 对应参考卷 Question 4.1 类型。

### 使用场景

题干出现：

```text
Find out the total number and the average ...
of ... who / whose ...
```

### 基本模板

```sql
SELECT COUNT(*) AS total_num,
       AVG(数字字段) AS avg_value
FROM 表名
WHERE 普通条件;
```

### 参考卷模板

题目：

```text
Find out the total number and the average age of the deputies who are older than 40.
```

答案：

```sql
SELECT COUNT(*) AS total_num,
       AVG(age) AS avg_age
FROM Deputy
WHERE age > 40;
```

### 常见聚合函数

| 函数       | 含义     | 题干关键词                      |
| ---------- | -------- | ------------------------------- |
| `COUNT(*)` | 统计行数 | `total number`                  |
| `SUM(x)`   | 求和     | `total amount / total duration` |
| `AVG(x)`   | 平均值   | `average age / average score`   |
| `MAX(x)`   | 最大值   | `maximum / highest`             |
| `MIN(x)`   | 最小值   | `minimum / lowest`              |

### 易错点

不要把普通字段和整体聚合混在一起。

错误：

```sql
SELECT name, COUNT(*)
FROM Deputy
WHERE age > 40;
```

如果没有 `GROUP BY`，`SELECT` 中通常只写聚合函数，不写普通字段。

------

## 3. 分组聚合模板

> 看到 `for each ... respectively`，基本就要写 `GROUP BY`。
> 对应参考卷 Question 4.2 类型。

### 使用场景

题干出现：

```text
for each annual session respectively
for each category respectively
for each deputy
for each course
```

### 基本模板

```sql
SELECT 分组字段,
       COUNT(*) AS total_num
FROM 表名
GROUP BY 分组字段;
```

### 带排序模板

```sql
SELECT 分组字段,
       COUNT(*) AS total_num
FROM 表名
GROUP BY 分组字段
ORDER BY total_num DESC, 分组字段 ASC;
```

没有写方向的第二排序键按 SQL 默认升序处理。因此“descending order of the total number followed by ASname”在本资料中统一解释为 `total_num DESC, ASname ASC`；若教师明确要求两个键都降序，则第二项改为 `DESC`。

若题目要求“每个实体”且应包含计数为 0 的实体，应从实体表出发并左连接明细表：

```sql
SELECT e.entity_id,
       COUNT(d.detail_id) AS total_num
FROM Entity e
LEFT JOIN Detail d ON d.entity_id = e.entity_id
GROUP BY e.entity_id;
```

此时必须计数明细表的非空主键；使用 `COUNT(*)` 会把左连接产生的占位行计为 1。

### 参考卷模板

题目：

```text
Find out the total number of the bills for each annual session respectively.
Please show the result in the descending order of the total number followed by ASname.
```

答案：

```sql
SELECT s.ASname,
       COUNT(b.number) AS total_num
FROM AnnualSession s
LEFT JOIN Bill b ON b.ASname = s.ASname
GROUP BY s.ASname
ORDER BY total_num DESC, s.ASname ASC;
```

### `SELECT` 与 `GROUP BY` 的关系

使用 `GROUP BY` 后，`SELECT` 中通常只能出现两类内容：

```text
1. GROUP BY 后面的分组字段；
2. 聚合函数结果。
```

正确：

```sql
SELECT ASname, COUNT(*) AS total_num
FROM Bill
GROUP BY ASname;
```

错误：

```sql
SELECT ASname, title, COUNT(*) AS total_num
FROM Bill
GROUP BY ASname;
```

原因：`title` 既不是分组字段，也不是聚合结果。

------

## 4. `WHERE` 与 `HAVING` 速查

> `WHERE` 筛选原始行；`HAVING` 筛选分组后的结果。

### 判断规则

| 条件类型     | 使用位置          | 示例                                  |
| ------------ | ----------------- | ------------------------------------- |
| 普通字段条件 | `WHERE`           | `age > 40`                            |
| 字符串条件   | `WHERE`           | `title LIKE '%education%'`            |
| 日期条件     | `WHERE`           | `startdate >= '2026-03-01'`           |
| 聚合结果条件 | `HAVING`          | `COUNT(*) > 10`                       |
| 平均值比较   | 子查询或 `HAVING` | `age < (SELECT AVG(age) FROM Deputy)` |

### `HAVING` 模板

```sql
SELECT 分组字段,
       COUNT(*) AS total_num
FROM 表名
GROUP BY 分组字段
HAVING COUNT(*) > 数值;
```

### 同时使用 `WHERE` 和 `HAVING`

题目：

```text
Find out the sessions that have more than 10 documentary films.
```

答案：

```sql
SELECT session_id,
       COUNT(*) AS total_num
FROM Film
WHERE category = 'documentary'
GROUP BY session_id
HAVING COUNT(*) > 10;
```

解释：

```text
category = 'documentary' 是单条记录条件，用 WHERE。
COUNT(*) > 10 是分组统计结果条件，用 HAVING。
```

### 易错点

错误：

```sql
SELECT session_id, COUNT(*) AS total_num
FROM Film
WHERE COUNT(*) > 10
GROUP BY session_id;
```

正确：

```sql
SELECT session_id, COUNT(*) AS total_num
FROM Film
GROUP BY session_id
HAVING COUNT(*) > 10;
```

------

## 5. 多表连接模板

> 输出字段来自多张表，或筛选条件字段和输出字段不在同一张表时，需要连接。

### 推荐写法：`JOIN ... ON ...`

```sql
SELECT a.字段1, b.字段2
FROM 表1 a
JOIN 表2 b ON a.连接字段 = b.连接字段
WHERE 普通条件;
```

### 传统写法：`FROM A, B WHERE ...`

```sql
SELECT a.字段1, b.字段2
FROM 表1 a, 表2 b
WHERE a.连接字段 = b.连接字段
  AND 普通条件;
```

两种写法等价。考试中推荐 `JOIN ... ON ...`，因为连接条件更清楚。

### 两表连接例子

题目：

```text
Find out the names of the deputies who have proposed at least one bill with the title containing "education fairness".
```

答案：

```sql
SELECT DISTINCT d.name
FROM Deputy d
JOIN Bill b ON d.ID = b.ID
WHERE b.title LIKE '%education fairness%';
```

### 三表连接模板

```sql
SELECT s.ASname,
       s.startdate,
       d.ID,
       d.name,
       COUNT(b.number) AS bill_num
FROM Bill b
JOIN Deputy d ON b.ID = d.ID
JOIN AnnualSession s ON b.ASname = s.ASname
GROUP BY s.ASname, s.startdate, d.ID, d.name;
```

这里以 `Deputy.ASname` 表示代表所属届次，并要求提案记录的 `ASname` 与之相同。类似题目若同时在实体表和明细表保存分组外键，应先采用题目给出的数据一致性约束，再决定连接条件；不要默认两个字段可以互换。

### 常见连接条件来源

```text
同名字段 + 类型相同 + 语义相关
```

例如：

```sql
Deputy.ID = Bill.ID
AnnualSession.ASname = Bill.ASname
AnnualSession.ASname = Deputy.ASname
```

------

## 6. 嵌套查询模板

> 适合处理平均值、最大值、最小值、属于某集合、至少存在一个等条件。

### 6.1 与平均值比较

题干：

```text
less than the average ...
greater than the average ...
```

模板：

```sql
SELECT 字段1, 字段2
FROM 表名
WHERE 数字字段 < (
    SELECT AVG(数字字段)
    FROM 表名
);
```

例：

```sql
SELECT ID, name, age
FROM Deputy
WHERE age < (
    SELECT AVG(age)
    FROM Deputy
);
```

### 6.2 与最大值比较

题干：

```text
with the maximum ...
highest ...
latest ...
```

模板：

```sql
SELECT 字段1, 字段2
FROM 表名
WHERE 字段 = (
    SELECT MAX(字段)
    FROM 表名
);
```

例：

```sql
SELECT name, age
FROM Deputy
WHERE age = (
    SELECT MAX(age)
    FROM Deputy
);
```

### 6.3 与最小值比较

题干：

```text
with the minimum ...
lowest ...
earliest ...
```

模板：

```sql
SELECT 字段1, 字段2
FROM 表名
WHERE 字段 = (
    SELECT MIN(字段)
    FROM 表名
);
```

例：

```sql
SELECT ASname, startdate
FROM AnnualSession
WHERE startdate = (
    SELECT MIN(startdate)
    FROM AnnualSession
);
```

### 6.4 属于子查询结果集合：`IN`

题干：

```text
who have proposed ...
whose ID is in ...
```

模板：

```sql
SELECT 外层字段
FROM 外层表
WHERE key字段 IN (
    SELECT key字段
    FROM 内层表
    WHERE 条件
);
```

例：

```sql
SELECT name
FROM Deputy
WHERE ID IN (
    SELECT ID
    FROM Bill
    WHERE title LIKE '%education fairness%'
);
```

### 6.5 是否存在：`EXISTS`

题干：

```text
at least one ...
exists ...
```

模板：

```sql
SELECT a.字段
FROM 外层表 a
WHERE EXISTS (
    SELECT *
    FROM 内层表 b
    WHERE b.外键 = a.主键
      AND 内层条件
);
```

例：

```sql
SELECT d.name
FROM Deputy d
WHERE EXISTS (
    SELECT *
    FROM Bill b
    WHERE b.ID = d.ID
);
```

注意：`EXISTS` 子查询必须写内外表关联条件，例如 `b.ID = d.ID`。

------

## 7. 复杂查询模板

> 对应 Question 4.3：多表连接 + 子查询 + 分组统计。

### 使用场景

题干出现：

```text
Find out the total number of ... for each A
whose numeric_field is less than the average numeric_field of all A.
Please show information including fields from multiple tables.
```

### 通用模板

```sql
SELECT t1.字段1,
       t1.字段2,
       a.key,
       a.name,
       COUNT(b.key) AS total_num
FROM A a
JOIN T1 t1 ON a.T1_key = t1.key
LEFT JOIN B b ON b.A_key = a.key
WHERE a.数字字段 < (
    SELECT AVG(数字字段)
    FROM A
)
GROUP BY t1.字段1, t1.字段2, a.key, a.name;
```

### 参考卷 Question 4.3 模板

```sql
SELECT s.ASname,
       s.startdate,
       d.ID,
       d.name,
       COUNT(b.number) AS bill_num
FROM Deputy d
JOIN AnnualSession s ON s.ASname = d.ASname
LEFT JOIN Bill b
       ON b.ID = d.ID
      AND b.ASname = d.ASname
WHERE d.age < (
    SELECT AVG(age)
    FROM Deputy
)
GROUP BY s.ASname, s.startdate, d.ID, d.name;
```

### 复杂查询拆解顺序

```text
1. 先看题目要求输出哪些字段。
2. 找每个字段来自哪张表。
3. 写 FROM 和 JOIN。
4. 写普通 WHERE 条件。
5. 把 average / maximum / minimum 写成子查询。
6. 看到 for each 就写 GROUP BY。
7. SELECT 中非聚合字段全部放进 GROUP BY。
```

------

## 8. 第四大题三类题型对照

| 题号 | 题干特征                                                 | 核心结构                      |
| ---- | -------------------------------------------------------- | ----------------------------- |
| 4.1  | `total number`、`average`、`whose ...`，没有 `for each`  | `WHERE + COUNT/AVG`           |
| 4.2  | `for each ... respectively`、`descending order`          | `GROUP BY + COUNT + ORDER BY` |
| 4.3  | 输出字段来自多张表，有平均值 / 最大值条件，有 `for each` | `JOIN + 子查询 + GROUP BY`    |

------

## 9. 练习入口

本章各节已各保留一个完整示例。更多题目见 [SQL 查询练手题](%E7%BB%83%E4%B9%A0/04_SQL%E6%9F%A5%E8%AF%A2%E7%BB%83%E6%89%8B%E9%A2%98_%E9%A2%98%E7%9B%AE.md)，完成后对照[参考答案](%E7%BB%83%E4%B9%A0/04_SQL%E6%9F%A5%E8%AF%A2%E7%BB%83%E6%89%8B%E9%A2%98_%E5%8F%82%E8%80%83%E7%AD%94%E6%A1%88.md)。参考卷 4.3 的完整拆解见[第 7 节](#7-复杂查询模板)。

------

## 10. 常见错误与修正

### 1. 聚合函数不能直接写在 `WHERE` 中

错误：

```sql
WHERE age < AVG(age)
```

正确：

```sql
WHERE age < (
    SELECT AVG(age)
    FROM Deputy
)
```

或者分组后筛选：

```sql
HAVING COUNT(*) > 10
```

### 2. 多表连接不能漏连接条件

错误：

```sql
SELECT d.name, b.title
FROM Deputy d, Bill b;
```

正确：

```sql
SELECT d.name, b.title
FROM Deputy d, Bill b
WHERE d.ID = b.ID;
```

### 3. `GROUP BY` 后输出字段要匹配

错误：

```sql
SELECT ASname, title, COUNT(*)
FROM Bill
GROUP BY ASname;
```

正确：

```sql
SELECT ASname, COUNT(*)
FROM Bill
GROUP BY ASname;
```

### 4. `IN` 和 `=` 不要混用

如果子查询返回多个值，使用 `IN`：

```sql
SELECT name
FROM Deputy
WHERE ID IN (
    SELECT ID
    FROM Bill
);
```

如果子查询只返回一个值，使用 `= / > / <`：

```sql
SELECT name
FROM Deputy
WHERE age = (
    SELECT MAX(age)
    FROM Deputy
);
```
