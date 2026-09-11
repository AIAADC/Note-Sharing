# 04 SQL 查询练手题（参考答案）

## Question 4. SQL Queries

There is a database used to describe an online learning platform. The database schemas are:

$$
CourseSession(\underline{session_id}: varchar(10),\ session_name: varchar(80),\ startdate: datetime,\ platform: varchar(50))
$$

$$
Instructor(\underline{instructor_id}: varchar(18),\ name: varchar(50),\ department: varchar(40),\ age: integer,\ session_id: varchar(10))
$$

$$
Lecture(\underline{lecture_id}: varchar(10),\ title: varchar(100),\ topic: varchar(30),\ duration: integer,\ session_id: varchar(10),\ instructor_id: varchar(18))
$$

---

### 4.1

Find out the titles and durations of the lectures whose topic is `'LLM'` and whose duration is greater than 60.

#### Answer

```sql
SELECT title, duration
FROM Lecture
WHERE topic = 'LLM'
  AND duration > 60;
```

#### Brief Explanation

本题是简单查询。输出字段是 `title` 和 `duration`，都来自 `Lecture` 表；筛选条件是 `topic = 'LLM'` 和 `duration > 60`。字符串条件要用英文单引号，数字条件不需要引号。

---

### 4.2

Find out the total number and the average age of the instructors whose department is `'AI'`.

#### Answer

```sql
SELECT COUNT(*) AS total_num,
       AVG(age) AS avg_age
FROM Instructor
WHERE department = 'AI';
```

#### Brief Explanation

本题是“筛选后整体聚合”。先用 `WHERE department = 'AI'` 筛选 AI 部门教师，再用 `COUNT(*)` 统计人数，用 `AVG(age)` 计算平均年龄。题目没有 `for each`，因此不需要 `GROUP BY`。

---

### 4.3

Find out the total number of lectures for each course session respectively. Please show the result in the descending order of the total number followed by `session_id`.

#### Answer

```sql
SELECT s.session_id,
       COUNT(l.lecture_id) AS total_num
FROM CourseSession s
LEFT JOIN Lecture l ON l.session_id = s.session_id
GROUP BY s.session_id
ORDER BY total_num DESC, s.session_id ASC;
```

#### Brief Explanation

`for each course session` 包含尚无讲座的场次，因此从 `CourseSession` 出发左连接 `Lecture`。`COUNT(l.lecture_id)` 对空场次返回 0；`COUNT(*)` 会把左连接占位行计为 1。排序先按总数降序，再按 `session_id` 升序。

---

### 4.4

Find out the departments whose average instructor age is greater than 40. Please show the information including `department` and the average age, and show the result in the descending order of the average age followed by `department`.

#### Answer

```sql
SELECT department,
       AVG(age) AS avg_age
FROM Instructor
GROUP BY department
HAVING AVG(age) > 40
ORDER BY avg_age DESC, department ASC;
```

#### Brief Explanation

本题是分组聚合并筛选分组结果。`average instructor age` 需要 `AVG(age)`，`departments` 表示按 `department` 分组。由于 `AVG(age) > 40` 是聚合后的组条件，不能写在 `WHERE` 中，应写在 `HAVING` 中。

---

### 4.5

Find out the total number of lectures for each instructor whose age is less than the average age of all instructors. Please show the information including `session_name`, `startdate`, `instructor_id`, `name`, and the number of lectures.

#### Answer

```sql
SELECT s.session_name,
       s.startdate,
       i.instructor_id,
       i.name,
       COUNT(l.lecture_id) AS lecture_num
FROM Instructor i
JOIN CourseSession s ON s.session_id = i.session_id
LEFT JOIN Lecture l
       ON l.instructor_id = i.instructor_id
      AND l.session_id = i.session_id
WHERE i.age < (
    SELECT AVG(age)
    FROM Instructor
)
GROUP BY s.session_name, s.startdate, i.instructor_id, i.name;
```

#### Brief Explanation

`session_name` 和 `startdate` 来自 `CourseSession`，教师信息来自 `Instructor`。从 `Instructor` 出发并左连接 `Lecture`，可以保留年龄低于平均值但讲座数为 0 的教师；`COUNT(l.lecture_id)` 对这类教师返回 0。所有非聚合输出字段都写入 `GROUP BY`。

该写法采用模式中的一致性约束：一条讲座的 `session_id` 应与其教师记录的 `session_id` 相同。若业务允许教师跨场次授课，题目必须另行说明 `session_name` 是教师所属场次还是讲座场次；在后一口径下，应按“教师 + 讲座场次”分组，而“零讲座教师”没有可对应的讲座场次。
