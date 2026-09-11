# 01 ODL 建模练手题（参考答案）

## Question 1. Database Modeling

### 1.1 Reference Answer

#### ODL design

```odl
interface Department (key departmentID) {
    attribute string departmentID;
    attribute string name;
    attribute string officeLocation;

    relationship Set<Student> students
        inverse Student::department;

    relationship Set<Event> organizedEvents
        inverse Event::organizer;
}

interface Student (key studentID) {
    attribute string studentID;
    attribute string name;
    attribute integer grade;

    relationship Department department
        inverse Department::students;

    relationship Set<Event> events
        inverse Event::participants;
}

interface Event (key eventID) {
    attribute string eventID;
    attribute string title;
    attribute string eventDate;

    relationship Department organizer
        inverse Department::organizedEvents;

    relationship Set<Student> participants
        inverse Student::events;
}
```

#### Relational database schemas

```text
Department(departmentID, name, officeLocation)
Primary key: departmentID

Student(studentID, name, grade, departmentID)
Primary key: studentID
Foreign key: departmentID references Department(departmentID)

Event(eventID, title, eventDate, departmentID)
Primary key: eventID
Foreign key: departmentID references Department(departmentID)

Participation(studentID, eventID)
Primary key: (studentID, eventID)
Foreign key: studentID references Student(studentID)
Foreign key: eventID references Event(eventID)
```

#### 中文简要说明

本题有三个实体：`Department`、`Student`、`Event`。`Department` 和 `Student` 是一对多联系，所以在 `Student` 表中加入 `departmentID` 外键；`Department` 和 `Event` 也是一对多联系，所以在 `Event` 表中加入 `departmentID` 外键。`Student` 和 `Event` 是多对多联系，因此单独建立 `Participation(studentID, eventID)` 联系表。

---

## Question 2. Database Modeling

### 2.1 Reference Answer

#### ODL design

```odl
interface Director (key directorID) {
    attribute string directorID;
    attribute string name;
    attribute string nationality;

    relationship Set<Film> films
        inverse Film::director;
}

interface Film (key filmID) {
    attribute string filmID;
    attribute string title;
    attribute integer duration;

    relationship Director director
        inverse Director::films;

    relationship Set<Actor> actors
        inverse Actor::films;
}

interface Actor (key actorID) {
    attribute string actorID;
    attribute string name;
    attribute integer age;

    relationship Set<Film> films
        inverse Film::actors;
}
```

#### Relational database schemas

```text
Director(directorID, name, nationality)
Primary key: directorID

Film(filmID, title, duration, directorID)
Primary key: filmID
Foreign key: directorID references Director(directorID)

Actor(actorID, name, age)
Primary key: actorID

StarsIn(filmID, actorID)
Primary key: (filmID, actorID)
Foreign key: filmID references Film(filmID)
Foreign key: actorID references Actor(actorID)
```

#### 中文简要说明

本题中 `Director` 和 `Film` 是一对多联系：一个导演可以导演多部电影，一部电影只有一个导演，所以把 `directorID` 放入 `Film` 表。`Film` 和 `Actor` 是多对多联系：一部电影有多个演员，一个演员也可以参演多部电影，所以建立 `StarsIn(filmID, actorID)` 联系表。

---

## Question 3. Database Modeling

### 3.1 Reference Answer

#### ODL design

```odl
interface Station (key stationID) {
    attribute string stationID;
    attribute string name;
    attribute string district;

    relationship Set<TransitLine> lines
        inverse TransitLine::stations;

    relationship Set<TransitLine> startOfLines
        inverse TransitLine::startStation;

    relationship Set<TransitLine> terminalOfLines
        inverse TransitLine::terminalStation;

    relationship Set<Incident> incidents
        inverse Incident::station;
}

interface TransitLine (key lineID) {
    attribute string lineID;
    attribute string lineName;

    relationship Station startStation
        inverse Station::startOfLines;

    relationship Station terminalStation
        inverse Station::terminalOfLines;

    relationship Set<Station> stations
        inverse Station::lines;
}

interface Incident (key incidentID) {
    attribute string incidentID;
    attribute string incidentDate;
    attribute string description;

    relationship Station station
        inverse Station::incidents;
}
```

#### Relational database schemas

```text
Station(stationID, name, district)
Primary key: stationID

TransitLine(lineID, lineName, startStationID, terminalStationID)
Primary key: lineID
Foreign key: startStationID references Station(stationID)
Foreign key: terminalStationID references Station(stationID)

Incident(incidentID, incidentDate, description, stationID)
Primary key: incidentID
Foreign key: stationID references Station(stationID)

LineStation(lineID, stationID)
Primary key: (lineID, stationID)
Foreign key: lineID references TransitLine(lineID)
Foreign key: stationID references Station(stationID)
```

#### 中文简要说明

本题中 `TransitLine` 的起点站和终点站都是单值联系，因此在 `TransitLine` 表中加入 `startStationID` 和 `terminalStationID` 两个外键，它们都引用 `Station(stationID)`。`TransitLine` 和 `Station` 的“经过站点”是多对多联系，因此建立 `LineStation(lineID, stationID)`。`Station` 和 `Incident` 是一对多联系，所以在 `Incident` 表中加入 `stationID` 外键。

---

## Question 4. Database Modeling

### 4.1 Reference Answer

#### ODL design

```odl
interface Instructor (key instructorID) {
    attribute string instructorID;
    attribute string name;
    attribute string title;

    relationship Set<Course> courses
        inverse Course::instructor;
}

interface Course (key courseID) {
    attribute string courseID;
    attribute string title;
    attribute integer credit;

    relationship Instructor instructor
        inverse Instructor::courses;

    relationship Set<Learner> learners
        inverse Learner::courses;
}

interface Learner (key learnerID) {
    attribute string learnerID;
    attribute string name;
    attribute string email;

    relationship Set<Course> courses
        inverse Course::learners;
}
```

#### Relational database schemas

```text
Instructor(instructorID, name, title)
Primary key: instructorID

Course(courseID, title, credit, instructorID)
Primary key: courseID
Foreign key: instructorID references Instructor(instructorID)

Learner(learnerID, name, email)
Primary key: learnerID

Enrollment(learnerID, courseID)
Primary key: (learnerID, courseID)
Foreign key: learnerID references Learner(learnerID)
Foreign key: courseID references Course(courseID)
```

#### 中文简要说明

本题中 `Instructor` 和 `Course` 是一对多联系：一个教师可以教多门课，一门课由一个教师教授，因此在 `Course` 表中加入 `instructorID` 外键。`Learner` 和 `Course` 是多对多联系：一个学习者可以选多门课，一门课也可以有多个学习者，因此建立 `Enrollment(learnerID, courseID)` 联系表。

---

## Question 5. Database Modeling

### 5.1 Reference Answer

#### ODL design

```odl
interface Museum (key museumID) {
    attribute string museumID;
    attribute string name;
    attribute string city;

    relationship Set<Exhibition> exhibitions
        inverse Exhibition::museum;
}

interface Exhibition (key exhibitionID) {
    attribute string exhibitionID;
    attribute string title;
    attribute string startDate;

    relationship Museum museum
        inverse Museum::exhibitions;

    relationship Set<Artifact> artifacts
        inverse Artifact::exhibitions;
}

interface Artifact (key artifactID) {
    attribute string artifactID;
    attribute string name;
    attribute string period;

    relationship Set<Exhibition> exhibitions
        inverse Exhibition::artifacts;
}
```

#### Relational database schemas

```text
Museum(museumID, name, city)
Primary key: museumID

Exhibition(exhibitionID, title, startDate, museumID)
Primary key: exhibitionID
Foreign key: museumID references Museum(museumID)

Artifact(artifactID, name, period)
Primary key: artifactID

Display(exhibitionID, artifactID)
Primary key: (exhibitionID, artifactID)
Foreign key: exhibitionID references Exhibition(exhibitionID)
Foreign key: artifactID references Artifact(artifactID)
```

#### 中文简要说明

本题中 `Museum` 和 `Exhibition` 是一对多联系：一个博物馆可以举办多个展览，一个展览由一个博物馆举办，因此在 `Exhibition` 表中加入 `museumID` 外键。`Exhibition` 和 `Artifact` 是多对多联系：一个展览展示多个展品，一个展品也可能出现在多个展览中，因此建立 `Display(exhibitionID, artifactID)` 联系表。
