# Lab 07 | Apply Constraints and Executing First Migration

## 1. Introduction

In the previous lab, we learned how to create Models, DbContext, Primary Keys, Foreign Keys and relationships between tables using Entity Framework Core.

In this lab, we will learn how to apply different constraints to our database and execute migrations.

Database constraints help us maintain correct, valid and consistent data.

For example:

- Two users should not have the same email address.
- Two roles should not have the same role name.
- Course credits should be between 1 and 6.
- Assignment maximum marks should be greater than zero.
- A new submission should automatically have the status `Submitted`.

We can implement these rules using Entity Framework Core and SQL Server.

## 2. Aim

To apply unique indexes, default values and check constraints using Entity Framework Core and execute migrations to create or update the database.


## 3. Understand the Project Folder Structure

We will continue with the same ASP.NET Core Web API project created in Lab 6.

```text
Lab6
│
├── Controllers
│
├── Data
│   └── AppDbContext.cs
│
├── Models
│   ├── Role.cs
│   ├── User.cs
│   ├── Course.cs
│   ├── Assignment.cs
│   └── Submission.cs
│
├── Migrations
│
├── appsettings.json
│
├── Program.cs
│
└── Lab6.csproj
```

**Important:** The `Migrations` folder is generated automatically when we execute the migration command. We do not need to create it manually.

---

## 5. What are Database Constraints?

A **database constraint** is a rule applied to a database table or column to maintain correct and valid data.

Constraints prevent users from inserting invalid or duplicate information into the database.

### Example

Suppose we have a Users table:

| UserId | FullName | Email |
|---|---|---|
| 1 | Rahul | rahul@gmail.com |
| 2 | Priya | priya@gmail.com |
| 3 | Amit | amit@gmail.com |

Now suppose another user tries to register using `rahul@gmail.com`.

We should not allow this because the email address already exists.

We can apply a unique index on the Email column to prevent duplicate email addresses.

### Types of Constraints Used in This Lab

| Constraint | Purpose | Example |
|---|---|---|
| Unique Index | Prevents duplicate values. | Email |
| Composite Unique Index | Prevents duplicate combinations of columns. | AssignmentId + StudentId |
| Default Value | Automatically assigns a value. | Credits = 3 |
| Check Constraint | Allows only values satisfying a condition. | Credits between 1 and 6 |

Let's understand each constraint one by one.

---

## 6. What is a Unique Index?

A **Unique Index** ensures that a column does not contain duplicate values.

For example, in our Course Management System, every user should have a different email address.

### Example

Consider the Roles table:

| RoleId | RoleName |
|---|---|
| 1 | Admin |
| 2 | Student |
| 3 | Faculty |

We should not allow another record with the role name `Admin`.

### How Does a Unique Index Work?

```text
          USERS TABLE
    -------------------------
    UserId | Name  | Email
    -------------------------
      1    | Rahul | rahul@gmail.com
      2    | Priya | priya@gmail.com
      3    | Amit  | amit@gmail.com

           UNIQUE INDEX
                |
                v
       Email must be unique
                |
                v
    Duplicate email is rejected
```

### Understanding Unique Index Configuration

In Entity Framework Core, we use Fluent API inside the `OnModelCreating()` method to configure a unique index.

The important methods are:

| Method | Purpose |
|---|---|
| `HasIndex()` | Selects the property or properties for an index. |
| `IsUnique()` | Makes the index unique. |

For example, a unique index on `RoleName` means that the database will not allow two roles with the same role name.

### Where Do We Apply Unique Indexes?

In this lab, we apply unique indexes on:

| Table | Column | Rule |
|---|---|---|
| Roles | RoleName | Role names must be unique. |
| Users | Email | Email addresses must be unique. |
| Courses | CourseCode | Course codes must be unique. |

**Remember:** A unique index is useful whenever a particular value must be unique in a table.

---

## 7. What is a Composite Unique Index?

A **Composite Unique Index** is an index created using two or more columns together.

It prevents the same combination of values from appearing more than once.

### Example

Suppose we have a Submissions table:

| SubmissionId | AssignmentId | StudentId |
|---|---|---|
| 1 | 101 | 1 |
| 2 | 101 | 2 |
| 3 | 102 | 1 |

Here:

- Student 1 submitted Assignment 101.
- Student 2 also submitted Assignment 101.
- Student 1 submitted Assignment 102.

All these records are allowed.

However, Student 1 should not have another separate submission record for Assignment 101.

Therefore, we create a composite unique index on `AssignmentId` and `StudentId`.

### Example of Allowed and Not Allowed Records

| AssignmentId | StudentId | Result |
|---|---|---|
| 101 | 1 | Allowed |
| 101 | 2 | Allowed |
| 102 | 1 | Allowed |
| 101 | 1 | Not Allowed |

The last record is not allowed because the combination `(101, 1)` already exists.

### How Does It Work?

```text
        COMPOSITE UNIQUE INDEX
                   |
          ---------------------
          |                   |
     AssignmentId          StudentId
          |                   |
          ---------+----------
                   |
          Checks both values
                   |
                   v
       Duplicate combination rejected
```

### Important Points

- The same AssignmentId can appear multiple times.
- The same StudentId can also appear multiple times.
- Only the combination of both values must be unique.

**Example:** A student can submit different assignments, and an assignment can have submissions from different students. But the same student cannot have duplicate submission records for the same assignment.

For the practical implementation, refer to the separate **Lab07_Code.md** file.

---

## 8. What is a Default Value?

A **Default Value** is a value automatically assigned by the database when a new record is inserted without providing a value for that column.

For example, suppose we create a new course but do not specify its credits.

We want the database to automatically assign 3 credits.

Instead of entering the value every time, we can configure a default value.

### Example

Suppose a new course is inserted without specifying Credits.

| CourseId | CourseTitle | Credits |
|---|---|---|
| 1 | C Programming | 3 |

The database automatically assigns `3` to Credits.

### Default Values Required in This Lab

| Property | Default Value | Purpose |
|---|---|---|
| IsActive | true | A newly created user is active. |
| IsDeleted | false | A newly created record is not deleted. |
| Credits | 3 | A new course gets 3 credits by default. |
| MaxMarks | 100 | A new assignment gets 100 maximum marks. |
| CreatedAt | GETUTCDATE() | Stores the current UTC date and time. |
| Status | Submitted | A new submission gets Submitted status. |

### How Do Default Values Work?

```text
       INSERT NEW RECORD
                |
                v
      Is a value provided?
                |
         --------------
         |            |
        Yes           No
         |            |
         v            v
    Use supplied   Use configured
       value        default value
```

### What is GETUTCDATE()?

`GETUTCDATE()` is a SQL Server function that returns the current UTC date and time.

For example, when a new course is inserted, SQL Server can automatically store its creation date and time.

### Difference Between HasDefaultValue() and HasDefaultValueSql()

Entity Framework Core provides two commonly used methods for configuring default values.

| HasDefaultValue() | HasDefaultValueSql() |
|---|---|
| Used for a fixed value. | Used for a SQL expression. |
| Example: 3 | Example: GETUTCDATE() |
| Database uses the specified value. | Database executes the SQL expression. |

**Remember:**

- `HasDefaultValue()` is used for fixed values.
- `HasDefaultValueSql()` is used when the database needs to execute a SQL expression.

For the practical implementation, refer to the separate **Lab07_Code.md** file.

---

## 9. What is a Check Constraint?

A **Check Constraint** is a database rule that ensures values satisfy a particular condition before they are stored.

It prevents invalid values from being inserted or updated.

### Example 1: Credits

In our Course table, credits must be between 1 and 6.

Allowed values:

```text
1, 2, 3, 4, 5, 6
```

Not allowed:

```text
0, 7, -1
```

SQL condition:

```sql
CHECK (Credits BETWEEN 1 AND 6)
```

### Example 2: MaxMarks

In our Assignment table, maximum marks must always be greater than zero.

SQL condition:

```sql
CHECK (MaxMarks > 0)
```

Allowed values:

```text
1, 10, 50, 100
```

Not allowed values:

```text
0, -10
```

### Example 3: Submission Status

In our Submission table, the status should contain only the following values:

- Submitted
- Graded
- Late

SQL condition:

```sql
CHECK (Status IN ('Submitted', 'Graded', 'Late'))
```

Not allowed values:

```text
Pending, Completed, Cancelled
```

### Understanding Check Constraints

| Constraint | Condition | Meaning |
|---|---|---|
| Credits | `BETWEEN 1 AND 6` | Credits must be from 1 to 6. |
| MaxMarks | `> 0` | Maximum marks must be greater than zero. |
| Status | `IN ('Submitted', 'Graded', 'Late')` | Only the listed statuses are allowed. |

### What is HasCheckConstraint()?

`HasCheckConstraint()` is a Fluent API method used to define a check constraint for a database table.

It accepts:

1. The name of the constraint.
2. The SQL condition that must be satisfied.

For example, `CK_Courses_Credits` can be used as the name of the constraint that checks the Credits column.

**Remember:** A check constraint validates data using a condition before allowing it to be stored.

For the practical implementation, refer to the separate **Lab07_Code.md** file.

---

## 10. What is Entity Framework Core Migration?

A **Migration** is a feature of Entity Framework Core that helps us keep the database structure synchronized with our C# models and configurations.

Suppose we add a unique index on the Email property.

Changing the C# configuration does not immediately create that index in SQL Server.

We need to generate and apply a migration.

### Simple Example

Before applying the unique index:

```text
Users Table
-------------------------
UserId | FullName | Email
```

After applying the unique index:

```text
Users Table
-------------------------
UserId | FullName | Email

Unique Index:
Email
```

Now the database prevents duplicate email addresses.

### Migration Process

```mermaid
flowchart TD
    A["Update Models and AppDbContext"] --> B["Add-Migration"]
    B --> C["Migration Files Generated"]
    C --> D["Update-Database"]
    D --> E["SQL Server Database Updated"]
```

### What Happens During Migration?

1. We make changes in our Models or DbContext.
2. We execute `Add-Migration`.
3. Entity Framework Core generates migration files.
4. We execute `Update-Database`.
5. Entity Framework Core applies the changes to SQL Server.

---

## 11. What is Add-Migration?

`Add-Migration` is a command used to generate migration files based on changes in our entity classes and DbContext configuration.

### Syntax

```powershell
Add-Migration MigrationName
```

### Example

```powershell
Add-Migration InitialCreate
```

This creates a migration named `InitialCreate`.

### What Files Are Generated?

After running the command, Entity Framework Core generates files inside the `Migrations` folder.

```text
Lab6
│
├── Migrations
│   ├── 20261202120000_InitialCreate.cs
│   └── AppDbContextModelSnapshot.cs
│
└── AppDbContext.cs
```

The timestamp and generated filenames will be different in your project.

### Understanding the Generated Files

- **Migration file:** Contains the database operations required to apply the changes.
- **Model Snapshot:** Stores the current EF Core model structure for comparison with future changes.

**Remember:** `Add-Migration` generates migration files. It does not itself apply those changes to SQL Server.

---

## 12. What is Update-Database?

`Update-Database` is a command used to apply pending migrations to the database.

### Syntax

```powershell
Update-Database
```

After executing this command:

- EF Core connects to SQL Server.
- It checks which migrations have not yet been applied.
- It executes the required database changes.
- It records the applied migration in the `__EFMigrationsHistory` table.

**Remember:** `Update-Database` applies the migration to the database.

### Difference Between Add-Migration and Update-Database

| Add-Migration | Update-Database |
|---|---|
| Generates migration files. | Applies migrations to the database. |
| Detects changes in the EF Core model. | Executes the database changes. |
| Does not apply the changes to SQL Server. | Updates SQL Server. |

---

## 13. Execute Migration in Visual Studio

Follow these steps to execute the migration.

### Step 1: Open Your Lab 6 Project

Open your existing Lab 6 ASP.NET Core Web API solution in Visual Studio.

### Step 2: Update AppDbContext.cs

Add the unique indexes, default values and check constraints inside the existing `OnModelCreating()` method.

For the complete implementation, refer to **Lab07_Code.md**.

### Step 3: Save All Files

Press:

```text
Ctrl + Shift + S
```

### Step 4: Build the Project

Press:

```text
Ctrl + Shift + B
```

Make sure there are no compilation errors.

### Step 5: Open Package Manager Console

In Visual Studio, go to:

```text
Tools
   |
   v
NuGet Package Manager
   |
   v
Package Manager Console
```

### Step 6: Select the Correct Project

Make sure your Web API project is selected in the **Default Project** dropdown of Package Manager Console.

### Step 7: Execute Add-Migration

If this is your first migration, execute:

```powershell
Add-Migration InitialCreate
```

If you already created and applied the Lab 6 migration, execute a new migration with a different name, for example:

```powershell
Add-Migration AddLab7Constraints
```

### Step 8: Execute Update-Database

```powershell
Update-Database
```

### Step 9: Verify the Database

Open SQL Server Management Studio (SSMS).

Connect to your SQL Server instance and refresh the database used in your `appsettings.json`.

Check whether the tables, indexes, default constraints and check constraints have been created.

**Important:** If Lab 6 already has an applied migration, do not create another `InitialCreate` migration. Create a new migration for the Lab 7 changes.

---

## 14. How to Verify the Constraints in SQL Server?

After executing `Update-Database`, we can verify the database constraints using SQL queries.

### A. Check Unique Indexes

Execute:

```sql
EXEC sp_helpindex 'Roles';

EXEC sp_helpindex 'Users';

EXEC sp_helpindex 'Courses';

EXEC sp_helpindex 'Submissions';
```

These commands display the indexes created on the respective tables.

### B. Check Check Constraints

Execute:

```sql
SELECT
    name,
    definition
FROM sys.check_constraints;
```

This query displays the check constraints available in the current database.

### C. Check Default Constraints

Execute:

```sql
SELECT
    name,
    definition
FROM sys.default_constraints;
```

This query displays the default constraints created in the database.

### D. Check Applied Migrations

Execute:

```sql
SELECT *
FROM __EFMigrationsHistory;
```

This table stores information about migrations already applied to the database.

---

## 15. Common Mistakes and Their Solutions

| Common Mistake | Solution |
|---|---|
| Duplicate emails already exist. | Remove or correct duplicate emails before creating the unique index. |
| Duplicate role names exist. | Make sure all role names are unique. |
| Duplicate AssignmentId and StudentId combinations exist. | Remove duplicate submission records. |
| `Add-Migration` command is not recognized. | Check whether EF Core Tools are installed. |
| Migration fails during execution. | Check the model configuration and existing database data. |
| Wrong database gets updated. | Verify the connection string in `appsettings.json`. |
| `InitialCreate` migration already exists. | Create a new migration with a different name. |
| Property not found error occurs. | Check whether the property exists in the corresponding Model class. |
| Check constraint rejects a value. | Insert only values satisfying the configured condition. |

### Important: Existing Duplicate Data

Suppose your Users table already contains:

| UserId | Email |
|---|---|
| 1 | student@gmail.com |
| 2 | student@gmail.com |

Now, if we try to create a unique index on Email, SQL Server will reject the operation because duplicate email addresses already exist.

Before creating a unique index, we should check for duplicate records.

**Check duplicate emails:**

```sql
SELECT Email, COUNT(*) AS Total
FROM Users
GROUP BY Email
HAVING COUNT(*) > 1;
```

**Check duplicate submission combinations:**

```sql
SELECT AssignmentId, StudentId, COUNT(*) AS Total
FROM Submissions
GROUP BY AssignmentId, StudentId
HAVING COUNT(*) > 1;
```

Correct the duplicate records before applying the migration.

---

## 16. Important Points to Remember

1. A Unique Index prevents duplicate values in a column.
2. A Composite Unique Index uses two or more columns together.
3. A Default Value is automatically assigned when a value is not supplied during insertion.
4. `GETUTCDATE()` returns the current UTC date and time in SQL Server.
5. A Check Constraint validates data using a specified condition.
6. `OnModelCreating()` is used to configure database rules using Fluent API.
7. `Add-Migration` generates migration files.
8. `Update-Database` applies pending migrations.
9. A migration must be applied before its changes are available in the database.
10. Existing duplicate records can prevent a unique index from being created.
11. Always preserve previous Lab 6 configurations when adding Lab 7 configurations.

---

**Practical Implementation:** Refer to `Lab07_Code.md` for the code required to configure and execute the constraints in this lab.
