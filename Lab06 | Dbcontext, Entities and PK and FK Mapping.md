# Lab 06 | DbContext, Entities and PK/FK Mapping

## 1. Required NuGet Packages

Entity Framework Core requires packages to work with databases.

Install the following packages using Package Manager Console:

```powershell
Install-Package Microsoft.EntityFrameworkCore
Install-Package Microsoft.EntityFrameworkCore.SqlServer
Install-Package Microsoft.EntityFrameworkCore.Tools
Install-Package Microsoft.EntityFrameworkCore.Design
```

| Package | Purpose |
|---|---|
| `Microsoft.EntityFrameworkCore` | Core functionality of EF Core. |
| `Microsoft.EntityFrameworkCore.SqlServer` | Connects EF Core with SQL Server. |
| `Microsoft.EntityFrameworkCore.Tools` | Provides commands for migrations. |
| `Microsoft.EntityFrameworkCore.Design` | Provides design-time support for EF Core. |

Use package versions compatible with your project.

---

## 2. Understand the Project Folder Structure

Before creating classes, let's understand where each file should be placed in an ASP.NET Core Web API project.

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
├── appsettings.json
│
└── Program.cs
```

## 3. What is a Model?

A **Model** is a C# class that represents the structure of data used in an application.

For example, if our application manages roles, we create a `Role` model containing properties such as `RoleId` and `RoleName`.

Models are generally stored inside the `Models` folder.

**Example:**

```text
Models
   |
   └── Role.cs
```

### What is an Entity?

An **Entity** is a class that Entity Framework Core maps to a database table.

For example, the `Role` class represents the `Roles` table.

In simple words:

- Model is a class that represents application data.
- When EF Core maps that class to a database table, it is called an Entity.

### Role.cs

Create `Role.cs` inside the `Models` folder.

```csharp
public class Role
{
    public int RoleId { get; set; }

    public string RoleName { get; set; } = string.Empty;
    
   //Navigation Property (One Role can have maltiple user)
    public ICollection<User> Users { get; set; } = new List<User>();
}
```

### Understanding the properties

- `RoleId`: Unique ID of each role. It will be the Primary Key.
- `RoleName`: Stores the role name, such as Admin, Student or Faculty.
- `Users`: Navigation property representing all users belonging to this role.

For example, a Role table may contain:

| RoleId | RoleName |
|---|---|
| 1 | Admin |
| 2 | Student |
| 3 | Faculty |

---

## 4. What are Data Annotations?

**Data Annotations are special attributes that we write above class properties to define rules and validations.**

They help Entity Framework Core understand how properties should be configured.

Data Annotations are written inside square brackets `[ ]`.

For example:

```csharp
[Key]
public int RoleId { get; set; }
```

Here, `[Key]` tells Entity Framework Core that `RoleId` is the Primary Key.

### Common Data Annotations

| Data Annotation | Purpose |
|---|---|
| `[Key]` | Defines a Primary Key. |
| `[Required]` | Makes a property required. |
| `[MaxLength(50)]` | Sets the maximum length of a string. |
| `[ForeignKey("Role")]` | Specifies a Foreign Key property for a relationship. |

### Example using Data Annotations

```csharp
using System.ComponentModel.DataAnnotations;

public class Role
{
    [Key]
    public int RoleId { get; set; }

    [Required]
    [MaxLength(50)]
    public string RoleName { get; set; } = string.Empty;

    public ICollection<User> Users { get; set; } = new List<User>();
}
```
```
public class User
{
    public int UserId { get; set; }

    public int RoleId { get; set; }

    [ForeignKey("RoleId")]
    public Role Role { get; set; }
}
```

**Remember:** Data Annotations allow us to define database rules directly inside the Model class.

---

## 5. What is DbContext?

`DbContext` is a class provided by Entity Framework Core.

It acts as a bridge between our C# application and the database.

We use DbContext to:

- Connect our application to the database.
- Access database tables.
- Insert new records.
- Update existing records.
- Delete records.
- Retrieve records from the database.
- Configure Primary Keys, Foreign Keys and relationships.

### Simple understanding

Instead of writing SQL queries for every operation, Entity Framework Core allows us to work with C# objects and translates our operations into SQL queries.

## 6. What is DbSet?

`DbSet` represents a collection of entities and is generally mapped to a database table.

For example:

```csharp
public DbSet<Role> Roles { get; set; }
```

### Example

```text
DbSet<Role> Roles
        |
        v
   ROLES TABLE
-----------------------
RoleId | RoleName
1      | Admin
2      | Student
3      | Faculty
```

We can use `Roles` to perform database operations such as retrieving, adding, updating and deleting role records.

**Easy way to remember:**

- DbContext manages the database.
- DbSet represents a particular table and its records.

## 7. Create DbContext Class

Create a folder named `Data` and add a class named `AppDbContext.cs`.

```text
Lab6
   |
   ├── Models
   |      ├── Role.cs
   |      └── User.cs
   |
   └── Data
          └── AppDbContext.cs
```

### AppDbContext.cs (Basic Version)

First, let's create a basic DbContext class and understand how to declare DbSet properties.

```csharp
using Microsoft.EntityFrameworkCore;
using Lab6.Models;

namespace Lab6.Data
{
    public class AppDbContext : DbContext
    {
        public AppDbContext(DbContextOptions<AppDbContext> options)
            : base(options)
        {
        }

        public DbSet<Role> Roles { get; set; }

        public DbSet<User> Users { get; set; }
    }
}
```

### Understanding the code

- `AppDbContext : DbContext` — our class inherits the functionality of EF Core's DbContext.
- Constructor — receives database configuration and passes it to the base DbContext.
- `DbSet<Role>` — represents the Roles table.
- `DbSet<User>` — represents the Users table.

---

## 8. What is OnModelCreating()?

`OnModelCreating()` is a method provided by Entity Framework Core inside the `DbContext` class.

It is used to configure how our Models will be mapped to database tables.

We use it to define:

- Primary Keys.
- Foreign Keys.
- Relationships between tables.
- Delete behaviors.
- Other database rules.

## 9. Configure Primary Key and Foreign Key Using Fluent API

**Fluent API** is a way of configuring database rules using methods inside the `OnModelCreating()` method.

Instead of writing attributes above Model properties, we configure database rules directly inside DbContext.

### A. Configure Primary Key

A **Primary Key (PK)** is a column that uniquely identifies each record in a table.

For example, every role has a unique RoleId.

```csharp
modelBuilder.Entity<Role>()
    .HasKey(r => r.RoleId);
```

This code defines `RoleId` as the Primary Key.

### B. Configure Foreign Key

A **Foreign Key (FK)** is a column that connects one table with another table.

For example, the `RoleId` column in the Users table connects each user with a role.

### C. Configure Role and User Relationship

```csharp
modelBuilder.Entity<User>()
    .HasOne(u => u.Role) //Each user is related to one role.
    .WithMany(r => r.Users) //One role can have many users
    .HasForeignKey(u => u.RoleId)
    .OnDelete(DeleteBehavior.NoAction); //Prevent automatic delteion
```

### Understanding the code

- `HasOne(u => u.Role)` — each user is associated with one role.
- `WithMany(r => r.Users)` — one role can have many users.
- `HasForeignKey(u => u.RoleId)` — specifies RoleId in the User table as the Foreign Key.
- `OnDelete(DeleteBehavior.NoAction)` — prevents the database from automatically deleting related users when a role is deleted.

### Relationship Diagram

```text
          ROLES
    -----------------
    RoleId (PK)
    RoleName
          |
          | One Role can have
          | many Users
          |
          v
          USERS
    -----------------
    UserId (PK)
    UserName
    RoleId (FK)
```

For example, the Student role can be assigned to many users, but each user belongs to one role.

### D. Complete AppDbContext.cs Code

Now that we understand DbContext, DbSet, Primary Keys, Foreign Keys and relationships, let's combine everything into one complete DbContext class.

**AppDbContext.cs**

```csharp
using Microsoft.EntityFrameworkCore;
using Lab6.Models;

namespace Lab6.Data
{
    public class AppDbContext : DbContext
    {
        public AppDbContext(DbContextOptions<AppDbContext> options)
            : base(options)
        {
        }

        // DbSet Properties
        public DbSet<Role> Roles { get; set; }

        public DbSet<User> Users { get; set; }

        // Configure Primary Keys and Relationships
        protected override void OnModelCreating(ModelBuilder modelBuilder)
        {
            base.OnModelCreating(modelBuilder);

            // Role Primary Key
            modelBuilder.Entity<Role>()
                .HasKey(r => r.RoleId);

            // User Primary Key
            modelBuilder.Entity<User>()
                .HasKey(u => u.UserId);

            // Role and User Relationship
            modelBuilder.Entity<User>()
                .HasOne(u => u.Role)
                .WithMany(r => r.Users)
                .HasForeignKey(u => u.RoleId)
                .OnDelete(DeleteBehavior.NoAction);
        }
    }
}
```

### Difference between Data Annotations and Fluent API

| Data Annotations | Fluent API |
|---|---|
| Written above Model properties. | Written inside `OnModelCreating()`. |
| Uses attributes such as `[Key]` and `[Required]`. | Uses methods such as `HasKey()` and `HasForeignKey()`. |
| Easy for simple configurations. | Provides more control over database configuration. |
| Example: `[Key]` | Example: `.HasKey(r => r.RoleId)` |

**Important:** Both approaches can configure database rules. Fluent API takes precedence when the same configuration is specified in both places.

### E. Delete Behavior

Delete behavior defines what happens to related records when a record is deleted.

Common delete behaviors:

| Delete Behavior | Meaning |
|---|---|
| `Cascade` | Automatically deletes related records. |
| `NoAction` | Does not automatically delete related records. The database prevents deletion if related records still exist. |
| `Restrict` | Prevents deletion when related records exist, where supported by the database provider. |

**Example:**

```csharp
.OnDelete(DeleteBehavior.NoAction);
```

Here, if we try to delete a Role that is assigned to existing Users, SQL Server will prevent the deletion.

---
## 10. Connection String in appsettings.json

A **connection string** contains information required to connect our application to the database.

Open `appsettings.json`.

```json
{
  "ConnectionStrings": {
    "Default": "Server=DESKTOP-ABC\\SQLEXPRESS;Database=CourseHubDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

---

## 11. Register DbContext in Program.cs

To use DbContext in our application, we must register it in `Program.cs`.

```csharp
using Lab6.Data;
using Microsoft.EntityFrameworkCore;

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("Default")));
```

### Understanding the code

- `AddDbContext()` — registers DbContext in the application's Dependency Injection container so it can be used in controllers and other services.
- `UseSqlServer()` — tells EF Core to use SQL Server.

**Important:** The connection string name in `Program.cs` must match the name in `appsettings.json`.
