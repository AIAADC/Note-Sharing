# 04 SQL 查询练手题（题目）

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

Write ONE SINGLE SQL statement to answer each of the following questions respectively.

### 4.1

Find out the titles and durations of the lectures whose topic is `'LLM'` and whose duration is greater than 60.

### 4.2

Find out the total number and the average age of the instructors whose department is `'AI'`.

### 4.3

Find out the total number of lectures for each course session respectively. Please show the result in the descending order of the total number followed by `session_id`.

### 4.4

Find out the departments whose average instructor age is greater than 40. Please show the information including `department` and the average age, and show the result in the descending order of the average age followed by `department`.

### 4.5

Find out the total number of lectures for each instructor whose age is less than the average age of all instructors. Please show the information including `session_name`, `startdate`, `instructor_id`, `name`, and the number of lectures.
