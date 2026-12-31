# Lab 07 | Apply Constraints and Executing Migrations

## 1. Introduction

In the previous lab, we learned how to create Models, DbContext, Primary Keys, Foreign Keys and relationships between tables using Entity Framework Core.

In this lab, we will learn how to apply different database constraints and create our database using Entity Framework Core Migrations.

Database constraints are rules that help us maintain correct, valid and consistent data.

We will implement rules using Entity Framework Core Fluent API and SQL Server.

## 2. Aim

To configure unique indexes, default values and check constraints using Entity Framework Core Fluent API and generate the initial database schema using migrations.

## 3. What are Database Constraints?

A database constraint is a rule applied to a table or column to ensure that only valid data is stored in the database.

Constraints help prevent duplicate and invalid records.

### Example

Suppose we have a Users table:

| UserId | FullName | Email |
|---|---|---|
| 1 | Rahul | rahul@gmail.com |
| 2 | Priya | priya@gmail.com |
| 3 | Amit | amit@gmail.com |

Now suppose another user tries to register using `rahul@gmail.com`.

We should not allow this because the email address already exists.

We can use a Unique Index to prevent duplicate email addresses.

### Types of Constraints Used in This Lab

| Constraint | Purpose | Example |
|---|---|---|
| Unique Index | Prevents duplicate values. | Email |
| Default Value | Automatically assigns a value. | Credits = 3 |
| Check Constraint | Allows only values satisfying a condition. | Credits between 1 and 6 |

Let's understand each constraint one by one.

---

## 4. What is a Unique Index?

A **Unique Index** is a database rule that prevents duplicate values in a particular column or combination of columns.

For example, in our Course Management System, every user should have a different email address.

### Example

Consider the Roles table:

| RoleId | RoleName |
|---|---|
| 1 | Admin |
| 2 | Student |
| 3 | Faculty |

We should not allow another record with the role name `Admin`.

Similarly, two users should not have the same email address.

### Methods Used in Fluent API

Entity Framework Core provides two important methods:

| Method | Purpose |
|---|---|
| `HasIndex()` | Selects the property on which we want to create an index. |
| `IsUnique()` | Makes the index unique. |

### Where Will We Apply Unique Indexes?

In our project, we will apply unique indexes to:

| Table | Column | Rule |
|---|---|---|
| Roles | RoleName | Role names must be unique. |
| Users | Email | Email addresses must be unique. |
| Courses | CourseCode | Course codes must be unique. |

**Remember:** A unique index is useful whenever a particular value should not be repeated in a table.

---

## 5. What is a Default Value?

A **Default Value** is a value automatically assigned by the database when a new record is inserted without providing a value for that column.

For example, suppose we create a new course but do not specify its credits.

We want the database to automatically assign 3 credits.

Instead of entering the value every time, we can configure a default value.

### Example

Suppose a new course is inserted without specifying Credits.

| CourseId | CourseTitle | Credits |
|---|---|---|
| 1 | C Programming | 3 |

The database automatically assigns `3` to the Credits column.

### How Do Default Values Work?

```text
       INSERT NEW RECORD
               |
               v
      Is a value provided?
               |
         -------------
         |           |
        YES          NO
         |           |
         v           v
    Use supplied   Use configured
       value       default value
```

**Remember:**

- `HasDefaultValue()` is used for fixed values.

---

## 6. What is a Check Constraint?

A **Check Constraint** is a database rule that ensures that values satisfy a particular condition before they are stored in the database.

It prevents invalid values from being inserted or updated.

### Example 1: Credits

In our Courses table, credits must be between 1 and 6.

**Allowed values:**

```text
1, 2, 3, 4, 5, 6
```

**Not allowed values:**

```text
0, 7, -1
```

SQL condition:

```sql
CHECK (Credits BETWEEN 1 AND 6)
```

### Check Constraints Summary

| Constraint | Condition | Meaning |
|---|---|---|
| Credits | BETWEEN 1 AND 6 | Credits must be from 1 to 6. |
| MaxMarks | > 0 | Maximum marks must be greater than zero. |
| Status | IN ('Submitted', 'Graded', 'Late') | Only the listed statuses are allowed. |

### What is HasCheckConstraint()?

`HasCheckConstraint()` is a Fluent API method used to define a check constraint for a database table.

It accepts:

1. The name of the constraint.
2. The SQL condition that must be satisfied.

For example:

`CK_Courses_Credits`

Here:

- `CK` represents Check Constraint.
- `Courses` represents the table name.
- `Credits` represents the column being checked.

**Remember:** A check constraint validates data using a specified condition before allowing it to be stored.

---

## 7. Where Do We Configure These Constraints?

In Entity Framework Core, we configure database rules using **Fluent API**.

We write these configurations inside the `OnModelCreating()` method of our DbContext class.

### What is OnModelCreating()?

`OnModelCreating()` is a method of the DbContext class that allows us to configure how our entity classes will be mapped to database tables.

We can configure:

- Primary Keys
- Foreign Keys
- Relationships
- Unique Indexes
- Default Values
- Check Constraints

### Basic Structure

```csharp
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    base.OnModelCreating(modelBuilder);

    // Configure database rules here
    //Primary key
     modelBuilder.Entity<Role>()
     .HasKey(r => r.RoleId);
     
     modelBuilder.Entity<User>()
     .HasKey(u => u.UserId);

     //Foreign key
     modelBuilder.Entity<User>()
     .HasOne(u => u.Role)
     .WithMany(r => r.Users)
     .HasForeignKey(u => u.RoleId)
     .OnDelete(DeleteBehavior.NoAction);

     //Unique index
     modelBuilder.Entity<Role>()
     .HasIndex(r => r.RoleName)
     .IsUnique();

     //Default values
     modelBuilder.Entity<User>()
    .Property(u => u.IsActive)
    .HasDefaultValue(true);

    //Check constraints
    modelBuilder.Entity<Course>()
    .ToTable(t => t.HasCheckConstraint("CK_Course_Credits",
          "Credits BETWEEN 1 AND 6"));

    modelBuilder.Entity<Submission>()
    .ToTable(t => t.HasCheckConstraint(
        "CK_Submission_Status",
        "Status IN ('Submitted', 'Graded', 'Late')"));
```

**Remember:** - HasIndex() → Works with indexes.
- Property() → Works with column properties.
---

## 8. What is Entity Framework Core Migration?

A **Migration** is a feature of Entity Framework Core that helps us create and update the database structure based on changes in our C# Models and DbContext configurations.

Suppose we add a unique index on the Email property.

Changing the C# configuration does not automatically create that index in SQL Server.

We need to generate and apply a migration.

### Migration Process

```text
    Update Models and DbContext
                |
                v
         Add-Migration
                |
                v
      Migration Files Generated
                |
                v
         Update-Database
                |
                v
       SQL Server Database
             Updated
```

### Why Do We Need Migrations?

Imagine we change our C# model by adding a new property.

The database does not automatically know about this change.

Migrations help us apply the required changes to the database without manually recreating all the tables.

**Remember:** Migrations keep our database structure synchronized with our Entity Framework Core model.

---

## 9. What is Add-Migration?

`Add-Migration` is a command used to generate migration files based on changes in our Models and DbContext configurations.

It compares the current EF Core model with the previous model snapshot and generates the required database operations.

### Syntax

```powershell
Add-Migration InitialCreate
```

### What Happens After Executing Add-Migration?

Entity Framework Core generates a `Migrations` folder automatically.

Example:

```text
Lab6
│
├── Migrations
│   ├── 20261230120000_InitialCreate.cs
│   └── AppDbContextModelSnapshot.cs
│
├── Data
│   └── AppDbContext.cs
│
└── Program.cs
```

### Understanding Generated Files

**1. Migration File**

The migration file contains the database operations required to create or modify tables, columns, indexes and constraints.

It mainly contains two methods:

- `Up()` – Contains the operations to apply the migration.
- `Down()` – Contains the operations to reverse the migration.

**2. Model Snapshot**

The model snapshot stores the current EF Core model structure.

EF Core uses it to compare the current model with the previous model when generating future migrations.

### Important

`Add-Migration` only generates migration files.

It does not create or update the actual database in SQL Server.

---

## 10. What is Update-Database?

`Update-Database` is a command used to apply pending migrations to the actual database.

After generating a migration, we must execute this command to apply the changes.

### Syntax

```powershell
Update-Database
```

### What Happens After Executing Update-Database?

1. EF Core reads the database connection string.
2. It connects to SQL Server.
3. It checks which migrations have not yet been applied.
4. It executes the required SQL commands.
5. It creates or updates database tables, indexes and constraints.
6. It records the applied migration in the `__EFMigrationsHistory` table.

**Remember:** `Update-Database` applies the generated migration to the actual database.

**Easy way to remember:**

- `Add-Migration` = Prepare the database changes.
- `Update-Database` = Apply the database changes.

---

**Remember:** Never create another migration with the same name as an existing migration.

**Important:** Adding a unique index to a table that already contains duplicate values will cause the migration to fail.
---
