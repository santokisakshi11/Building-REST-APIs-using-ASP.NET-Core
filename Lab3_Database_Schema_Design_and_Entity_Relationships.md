# Lab 3 -- Understanding Database Schema Design and Entity Relationships

## Learning objectives

By the end of this lab, students should be able to:

-   Explain database schema design.
-   Identify entities and attributes.
-   Understand primary keys and foreign keys.
-   Identify one-to-one, one-to-many, and many-to-many relationships.
-   Explain 1NF, 2NF, and 3NF using simple examples.
-   Create related tables using SQL Server syntax.
-   Retrieve related information using `JOIN`.

------------------------------------------------------------------------

# 1. What is a database?

A **database** is an organized collection of information. It allows us
to store, retrieve, update, and delete information.

### Real-life example

Imagine a college has to maintain information about students,
departments, faculty members, and courses. Instead of keeping all this
information in separate notebooks, the college can store it in a
database.

For example:

    StudentId StudentName   Department
  ----------- ------------- ------------
            1 Rahul         Computer
            2 Priya         IT
            3 Amit          Computer

This is a small example of information stored in a table.

# 2. What is database schema design?

**Database schema design** means planning the structure of a database
before creating it.

It involves deciding:

1.  What information should be stored?
2.  What tables are required?
3.  What columns should each table contain?
4.  What is the primary key of each table?
5.  How are the tables related?
6.  How can unnecessary duplicate data be reduced?

Think of a database schema as the **blueprint of a house**. A builder
plans the rooms and their connections before constructing the house.
Similarly, a developer plans tables and their relationships before
creating the database.

------------------------------------------------------------------------

# 3. Identify entities

An **entity** is a real-world object or concept about which we want to
store information.

For a College Management System, possible entities are:

-   Student
-   Department
-   Faculty
-   Course

Each entity will usually become a table in the database.

### Picture: entities in a college system

``` mermaid
flowchart TD
    A[College Management System]
    A --> B[Student]
    A --> C[Department]
    A --> D[Faculty]
    A --> E[Course]
```

**Explain to students:** If we need to store information about students,
we create a Student table. If we need to store information about
departments, we create a Department table.

# 4. Identify attributes

An **attribute** is a property or detail of an entity. Attributes become
columns in a table.

For example, a Student entity may have:

-   StudentId
-   StudentName
-   Email
-   Age
-   DepartmentId

### Student table

    StudentId StudentName   Email               Age   DepartmentId
  ----------- ------------- ----------------- ----- --------------
          101 Rahul         rahul@gmail.com      20              1
          102 Priya         priya@gmail.com      21              2
          103 Amit          amit@gmail.com       20              1

### Important database terms

  Term        Meaning                             Example
  ----------- ----------------------------------- ---------------
  Entity      Object we store information about   Student
  Attribute   Property of an entity; a column     StudentName
  Record      One complete row of information     Rahul's row
  Table       Collection of related records       Student table

------------------------------------------------------------------------

# 5. Primary key

A **Primary Key (PK)** is a column, or a set of columns, that uniquely
identifies each row in a table.

Example:

    StudentId (PK) StudentName
  ---------------- -------------
               101 Rahul
               102 Priya
               103 Amit

### Rules of a primary key

1.  Every primary-key value must be unique.
2.  A primary key cannot contain `NULL`.
3.  A table has one primary-key constraint, although that key can
    contain multiple columns.

**Ask students:** Can two students have the same name?

Yes. But should two different student records have the same StudentId?

No. That is why we use a unique identifier such as StudentId.

------------------------------------------------------------------------

# 6. Foreign key

A **Foreign Key (FK)** is a column, or set of columns, in one table that
refers to a candidate key (commonly the primary key) in another table.

Consider these two tables.

### Department table

    DepartmentId (PK) DepartmentName
  ------------------- ----------------
                    1 Computer
                    2 IT
                    3 Mechanical

### Student table

    StudentId (PK) StudentName     DepartmentId (FK)
  ---------------- ------------- -------------------
               101 Rahul                           1
               102 Priya                           2
               103 Amit                            1

Here:

-   `DepartmentId` in the Department table is the Primary Key.
-   `DepartmentId` in the Student table is a Foreign Key.
-   The foreign key connects a student to an existing department.

### Picture: Department and Student relationship

``` mermaid
erDiagram
    DEPARTMENT ||--o{ STUDENT : has
    DEPARTMENT {
        int DepartmentId PK
        string DepartmentName
    }
    STUDENT {
        int StudentId PK
        string StudentName
        int DepartmentId FK
    }
```

A foreign-key constraint also helps prevent a student from referring to
a department that does not exist.

------------------------------------------------------------------------

# 7. Types of entity relationships

There are three common relationship types.

## A. One-to-One (1:1)

One record in the first table is associated with at most one record in
the second table, and vice versa.

**Example: Person and Passport**

-   A person has one passport record in this simplified example.
-   A passport record belongs to one person.

``` mermaid
erDiagram
    PERSON ||--o| PASSPORT : has
    PERSON {
        int PersonId PK
        string PersonName
    }
    PASSPORT {
        int PassportId PK
        int PersonId FK
    }
```

Example data:

**Person**

    PersonId (PK) PersonName
  --------------- ------------
                1 Rahul
                2 Priya

**Passport**

    PassportId (PK)   PersonId (FK, UNIQUE)
  ----------------- -----------------------
                501                       1
                502                       2

To enforce this one-to-one relationship, `PersonId` in Passport must be
both a foreign key and unique.

## B. One-to-Many (1:N)

One record in the first table can be related to many records in the
second table. Each record in the second table belongs to one record in
the first table.

**Example: Department and Students**

-   One department can have many students.
-   Each student belongs to one department in this example.

``` mermaid
erDiagram
    DEPARTMENT ||--o{ STUDENT : has
    DEPARTMENT {
        int DepartmentId PK
        string DepartmentName
    }
    STUDENT {
        int StudentId PK
        string StudentName
        int DepartmentId FK
    }
```

Example:

**Department**

    DepartmentId DepartmentName
  -------------- ----------------
               1 Computer

**Student**

    StudentId StudentName     DepartmentId
  ----------- ------------- --------------
          101 Rahul                      1
          102 Amit                       1
          103 Karan                      1

Notice that the same DepartmentId can appear in multiple Student rows.

## C. Many-to-Many (M:N)

Many records in the first table can be related to many records in the
second table.

**Example: Students and Courses**

-   One student can enroll in many courses.
-   One course can have many students.

A relational database implements this relationship using a third table
called a **junction table**, **bridge table**, or **link table**.

``` mermaid
erDiagram
    STUDENT ||--o{ ENROLLMENT : makes
    COURSE ||--o{ ENROLLMENT : includes
    STUDENT {
        int StudentId PK
        string StudentName
    }
    COURSE {
        int CourseId PK
        string CourseName
    }
    ENROLLMENT {
        int EnrollmentId PK
        int StudentId FK
        int CourseId FK
    }
```

Example:

**Student**

    StudentId StudentName
  ----------- -------------
            1 Rahul
            2 Priya

**Course**

    CourseId CourseName
  ---------- ------------
         101 C
         102 Java

**Enrollment**

    EnrollmentId   StudentId (FK)   CourseId (FK)
  -------------- ---------------- ---------------
               1                1             101
               2                1             102
               3                2             101

The Enrollment table connects students and courses.

### Relationship revision

  -----------------------------------------------------------------------
  Relationship            Meaning                 Example
  ----------------------- ----------------------- -----------------------
  One-to-One              One record relates to   Person--Passport
                          one record              

  One-to-Many             One record relates to   Department--Students
                          many records            

  Many-to-Many            Many records relate to  Students--Courses
                          many records            
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 8. What is normalization?

**Normalization** is the process of organizing data into well-structured
tables to reduce unnecessary duplication and avoid data problems.

Explain with this example.

### Before normalization

Suppose we store student and department information in one table:

    StudentId StudentName   DepartmentName   HOD
  ----------- ------------- ---------------- -----------
            1 Rahul         Computer         Mr. Patel
            2 Amit          Computer         Mr. Patel
            3 Priya         IT               Mr. Shah
            4 Karan         IT               Mr. Shah

Problems:

-   Department names are repeated.
-   HOD names are repeated.
-   If the Computer department's HOD changes, we must update multiple
    rows.
-   If one row is missed, the database may contain inconsistent
    information.

Normalization helps us organize this information into related tables.

### How does JOIN work?

The Student table contains DepartmentId, while the Department table
contains DepartmentName.

`INNER JOIN` matches rows where the DepartmentId values are equal.

``` mermaid
flowchart LR
    A[Student table<br/>StudentId, StudentName, DepartmentId]
    B[Department table<br/>DepartmentId, DepartmentName]
    A --> C{Match DepartmentId}
    B --> C
    C --> D[Combined result<br/>Student name + Department name]
```

------------------------------------------------------------------------

# 10. Complete database design process

Use this workflow whenever you design a database for a new application.

``` mermaid
flowchart TD
    A[Understand application requirements]
    B[Identify entities]
    C[Identify attributes]
    D[Choose primary keys]
    E[Identify relationships]
    F[Apply normalization]
    G[Create tables]
    H[Add primary key and foreign key constraints]
    I[Insert sample data and test]
    A --> B --> C --> D --> E --> F --> G --> H --> I
```

    Step What should be done?
  ------ -------------------------------------------------------
       1 Understand what information the application needs
       2 Identify entities such as Student and Department
       3 Identify attributes such as StudentName and Email
       4 Select a primary key for each table
       5 Identify relationships between tables
       6 Apply normalization to reduce unnecessary duplication
       7 Create tables using SQL
       8 Add primary-key and foreign-key constraints
       9 Insert sample data and test the database

------------------------------------------------------------------------

# Final revision

  Concept           Remember
  ----------------- ----------------------------------------------------
  Database Schema   Blueprint or structure of the database
  Entity            Object about which information is stored
  Attribute         Column or property
  Record            Row
  Primary Key       Uniquely identifies a row
  Foreign Key       Connects related tables
  1:1               One-to-One
  1:N               One-to-Many
  M:N               Many-to-Many
  Normalization     Organizes data and reduces unnecessary duplication
  JOIN              Retrieves related data from multiple tables
