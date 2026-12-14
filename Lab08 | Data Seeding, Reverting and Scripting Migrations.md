# Lab 8 – Data Seeding, Reverting and Scripting Migrations

## 1. Aim

To seed initial relational data with explicit primary and foreign keys and manage database schema history by applying, reverting, removing, and reapplying migrations in Entity Framework Core.

## 2. Introduction to Data Seeding

**Data Seeding** means inserting initial or default records into database tables automatically.

For example, when we create a Student Management System, we may want some default roles:

- Admin
- Faculty
- Student

Instead of manually inserting these records every time, we can use Entity Framework Core's `HasData()` method.

### Why do we need Data Seeding?

1. To insert default records into the database.
2. To avoid manually inserting the same data every time.
3. To provide required initial data to the application.
4. To maintain consistent data across database environments.

## 5. Project Structure

The following files are used in this practical:

```text
Lab6
│
├── Data
│   └── AppDbContext.cs
│
├── Models
│   ├── Role.cs
│   ├── User.cs
│   └── Course.cs
│
├── Migrations
│   ├── InitialCreate.cs
│   ├── SeedData.cs
│   └── AppDbContextModelSnapshot.cs
│
└── Program.cs
```

## 7. Step 1 – Configure Data Seeding in AppDbContext

Open:

`Data/AppDbContext.cs`

Inside the `OnModelCreating()` method, add the following code.

### A. Seed Roles

```csharp
modelBuilder.Entity<Role>().HasData(
    new Role
    {
        RoleId = 1,
        RoleName = "Admin"
    },
    new Role
    {
        RoleId = 2,
        RoleName = "Faculty"
    },
    new Role
    {
        RoleId = 3,
        RoleName = "Student"
    }
);
```

**Explanation:**

- `modelBuilder.Entity<Role>()` selects the Role entity.
- `HasData()` tells EF Core which initial records should be inserted.
- `RoleId` is provided explicitly instead of being generated automatically.
- Three default roles are created.

### B. Seed Users

```csharp
modelBuilder.Entity<User>().HasData(

    // Admin
    new User
    {
        UserId = 1,
        RoleId = 1,
        FullName = "Admin User",
        Email = "admin@coursehub.com",
        PasswordHash = "Admin@123",
        ProfilePicturePath = null,
        IsActive = true,
        IsDeleted = false,
        CreatedAt = new DateTime(2026, 1, 1),
        UpdatedAt = null
    },

    // Faculty
    new User
    {
        UserId = 2,
        RoleId = 2,
        FullName = "Faculty User",
        Email = "faculty@coursehub.com",
        PasswordHash = "Faculty@123",
        ProfilePicturePath = null,
        IsActive = true,
        IsDeleted = false,
        CreatedAt = new DateTime(2026, 1, 1),
        UpdatedAt = null
    },

    // Student 1
    new User
    {
        UserId = 3,
        RoleId = 3,
        FullName = "Student One",
        Email = "student1@coursehub.com",
        PasswordHash = "Student1@123",
        ProfilePicturePath = null,
        IsActive = true,
        IsDeleted = false,
        CreatedAt = new DateTime(2026, 1, 1),
        UpdatedAt = null
    },

    // Student 2
    new User
    {
        UserId = 4,
        RoleId = 3,
        FullName = "Student Two",
        Email = "student2@coursehub.com",
        PasswordHash = "Student2@123",
        ProfilePicturePath = null,
        IsActive = true,
        IsDeleted = false,
        CreatedAt = new DateTime(2026, 1, 1),
        UpdatedAt = null
    }
);
```

**Explanation:**

- `UserId` is the Primary Key of the Users table.
- `RoleId` is the Foreign Key that connects each user with a role.
- `FullName` stores the user's name.
- `Email` stores the user's email address.
- `IsActive` indicates whether the account is active.
- `CreatedAt` stores the user's creation date.

**Why are we providing RoleId manually?**

Because each user must be connected to an existing role.

For example:

```csharp
UserId = 1,
RoleId = 1
```

This means that the first user belongs to the Admin role.

### Understanding the relationship

```text
             ROLES
       -----------------
       RoleId (PK)
       RoleName
             |
             | RoleId (FK)
             |
             v
             USERS
       -----------------
       UserId (PK)
       FullName
       RoleId (FK)
             |
             | FacultyId (FK)
             |
             v
            COURSES
       -----------------
       CourseId (PK)
       CourseTitle
       FacultyId (FK)
```

This shows how the seeded records are connected through their Primary Keys and Foreign Keys.

## 8. Step 2 – Create a Migration

After adding the `HasData()` code, open **Package Manager Console** in Visual Studio.

Run:

```powershell
Add-Migration SeedData
```

**Explanation:**

- `Add-Migration` creates a new migration.
- `SeedData` is the name of the migration.
- EF Core compares the current model with the previous model snapshot.
- It generates migration instructions for inserting the seed records.

After executing the command, EF Core creates migration files inside the `Migrations` folder.

In our project, the migration is:

`20261127130006_SeedData.cs`

## 9. Step 3 – Apply the Migration

Run the following command:

```powershell
Update-Database
```

**Explanation:**

- This command applies pending migrations to the database.
- EF Core executes the migration's `Up()` method.
- The seeded records are inserted into the database.

## 10. Understanding Up() and Down() Methods

Every EF Core migration contains two important methods.

### Up() Method

The `Up()` method contains the operations that are executed when a migration is applied.

In our `SeedData` migration, it inserts the records.

Example:

```csharp
migrationBuilder.InsertData(
    table: "Roles",
    columns: new[] { "RoleId", "RoleName" },
    values: new object[,]
    {
        { 1, "Admin" },
        { 2, "Faculty" },
        { 3, "Student" }
    });
```

### Down() Method

The `Down()` method contains the operations used to reverse the migration.

In our `SeedData` migration, it deletes the inserted records.

Example:

```csharp
migrationBuilder.DeleteData(
    table: "Courses",
    keyColumn: "CourseId",
    keyValue: 1);
```

**Remember:**

- `Up()` = Apply migration.
- `Down()` = Reverse migration.

## 11. Step 4 – Reverting a Migration

Sometimes we want to undo the latest migration.

For example, suppose we have two migrations:

```text
InitialCreate
      |
      v
SeedData
```

If both migrations are applied and we want to go back to `InitialCreate`, run:

```powershell
Update-Database InitialCreate
```

**What happens?**

1. EF Core checks the current applied migration.
2. It executes the `Down()` method of `SeedData`.
3. The seeded records are removed.
4. The database returns to the state after `InitialCreate`.

**Important:** This command does not delete the migration file from the project. It only reverts the database to the selected migration.

## 12. Step 6 – Removing a Migration

After reverting a migration, we may want to remove its migration file from the project.

Run:

```powershell
Remove-Migration
```

**Explanation:**

- This command removes the latest migration from the project.
- It also updates the model snapshot.
- It does not remove an already-applied migration directly from the database.

**Important:** If the latest migration is already applied, first revert the database to the previous migration using `Update-Database InitialCreate`, and then run `Remove-Migration`.

## 13. Step 7 – Reapplying a Migration

Suppose we have reverted the database to `InitialCreate`, but the `SeedData` migration still exists.

To apply it again, run:

```powershell
Update-Database
```

**What happens?**

1. EF Core checks which migrations are already applied.
2. It finds that `SeedData` is pending.
3. It executes the `Up()` method.
4. The seeded records are inserted again.

## 14. Step 8 – Scripting Migrations

Sometimes we need to generate SQL scripts instead of directly applying migrations.

A SQL script contains database commands such as:

- CREATE TABLE
- INSERT
- UPDATE
- DELETE
- DROP TABLE

### Generate a SQL script

Run:

```powershell
Script-Migration
```

This generates a SQL script for pending migrations.

### Generate a script between two migrations

Run:

```powershell
Script-Migration InitialCreate SeedData
```

This generates a SQL script containing the changes from `InitialCreate` to `SeedData`.

**Important:** Generating a script does not automatically execute it against the database. The script must be executed separately using a suitable SQL tool, such as SQL Server Management Studio.

## 15. Important Migration Commands

| Command | Purpose |
|---|---|
| `Add-Migration SeedData` | Creates a new migration |
| `Update-Database` | Applies pending migrations |
| `Update-Database InitialCreate` | Reverts the database to InitialCreate |
| `Remove-Migration` | Removes the latest migration from the project |
| `Script-Migration` | Generates a SQL migration script |
| `Script-Migration InitialCreate SeedData` | Generates a script between two migrations |
| `Script-Migration -Idempotent` | Generates a script that checks migration history before applying changes |

## 16. Practical Execution Flow

Follow this order to understand the complete practical:

**First time – Create and apply seed data**

```powershell
Add-Migration SeedData
Update-Database
```

**Revert the migration**

```powershell
Update-Database InitialCreate
```

**Remove the migration**

```powershell
Remove-Migration
```

**Create the migration again**

```powershell
Add-Migration SeedData
```

**Apply it again**

```powershell
Update-Database
```

**Generate a SQL script**

```powershell
Script-Migration
```

## 18. Important Points to Remember

- Data seeding inserts initial records into database tables.
- `HasData()` is used to configure seed data.
- Primary Keys must be explicitly provided for seeded entities.
- Foreign Keys connect related records.
- Parent records should be seeded before dependent records.
- `Up()` applies a migration.
- `Down()` reverses a migration.
- `Update-Database` applies pending migrations.
- `Remove-Migration` removes the latest migration from the project.
- `Script-Migration` generates SQL scripts.
- EF Core maintains migration history in `__EFMigrationsHistory`.

**Security note:** The sample project uses readable demonstration strings in the `PasswordHash` field. Real applications must store securely generated password hashes, never plain-text passwords.
