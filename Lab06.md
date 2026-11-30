# Lab 6: DbContext, Entities and PK/FK Mapping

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

## 2. What is an Entity?

An **Entity** is a C# class that represents a table in a database.

For example, a Role table contains RoleId and RoleName. We create a C# class named `Role` to represent this table.

### Role.cs

```csharp
public class Role
{
    public int RoleId { get; set; }

    public string RoleName { get; set; } = string.Empty;

    public ICollection<User> Users { get; set; }
}
```

### Understanding the properties

- `RoleId`: Unique ID of each role. It is the Primary Key.
- `RoleName`: Stores the name of the role, such as Admin, Student or Faculty.
- `Users`: Navigation property that represents all users belonging to this role.

For example, a Role table may contain:

| RoleId | RoleName |
|---|---|
| 1 | Admin |
| 2 | Student |
| 3 | Faculty |

---

## 3. What is DbContext?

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

```text
C# Application
      |
      v
   DbContext
      |
      v
   Database
```

Instead of writing SQL queries for every operation, Entity Framework Core allows us to work with C# objects and translates our operations into SQL queries.

---

## 4. What is DbSet?

`DbSet` represents a collection of entities and is generally mapped to a database table.

For example:

```csharp
public DbSet<Role> Roles { get; set; }
```

Here:

- `Role` is the entity class.
- `Roles` is the DbSet.
- `Roles` represents the Role table in the database.

### Example

```text
DbSet<Role> Roles
        |
        v
   ROLE TABLE
-----------------------
RoleId | RoleName
1      | Admin
2      | Student
3      | Faculty
```

We can use `Roles` to perform database operations such as retrieving, adding, updating and deleting role records.

---

## 5. Create DbContext Class

Create a folder named `Data` and add `AppDbContext.cs`.

### AppDbContext.cs

```csharp
using Microsoft.EntityFrameworkCore;

public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options)
        : base(options)
    {
    }

    public DbSet<Role> Roles { get; set; }
    public DbSet<User> Users { get; set; }

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        // Role Primary Key
        modelBuilder.Entity<Role>()
            .HasKey(r => r.RoleId);

        // Role and User Relationship
        modelBuilder.Entity<User>()
            .HasOne(u => u.Role)
            .WithMany(r => r.Users)
            .HasForeignKey(u => u.RoleId)
            .OnDelete(DeleteBehavior.NoAction);
    }
}
```

### Understanding the code

- `AppDbContext : DbContext` — our class inherits the functionality of EF Core's DbContext.
- Constructor — receives database configuration and passes it to the base DbContext.
- `DbSet<Role>` — represents the Role table.
- `DbSet<User>` — represents the User table.
- `OnModelCreating()` — used to configure entity properties, keys, relationships and other database rules.

---

## 6. Primary Key and Foreign Key

### Primary Key (PK)

A Primary Key uniquely identifies each record in a table.

Example: `RoleId` identifies each role.

### Foreign Key (FK)

A Foreign Key connects one table with another table.

Example: `RoleId` in the User table refers to `RoleId` in the Role table.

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

---

## 7. Relationship Mapping Using Fluent API

```csharp
// Role and User Relationship
modelBuilder.Entity<User>()
    .HasOne(u => u.Role)
    .WithMany(r => r.Users)
    .HasForeignKey(u => u.RoleId)
    .OnDelete(DeleteBehavior.NoAction);
```

### Explanation

| Code | Meaning |
|---|---|
| `Entity<User>()` | Configures the User entity. |
| `HasOne(u => u.Role)` | One User has one Role. |
| `WithMany(r => r.Users)` | One Role can have many Users. |
| `HasForeignKey(u => u.RoleId)` | RoleId in User is the Foreign Key. |
| `OnDelete(DeleteBehavior.NoAction)` | Prevents automatic deletion of related Users when a Role is deleted. |

### Delete Behavior

- `Cascade`: Automatically deletes related records.
- `NoAction`: Does not automatically delete related records. The database prevents deletion if related records still exist.

---

## 8. Connection String in appsettings.json

A **connection string** contains information required to connect our application to the database.

Create or open `appsettings.json`.

```json
{
  "ConnectionStrings": {
    "Default": "Server=YOUR_SERVER_NAME;Database=CourseHubDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

### Understanding the connection string

| Property | Meaning |
|---|---|
| `Server` | SQL Server instance name. |
| `Database` | Database name to connect to. |
| `Trusted_Connection=True` | Uses Windows Authentication. |
| `TrustServerCertificate=True` | Trusts the server certificate for the connection. |

### Example

If your SQL Server name is `DESKTOP-ABC\\SQLEXPRESS` and database name is `CourseHubDb`:

```json
{
  "ConnectionStrings": {
    "Default": "Server=DESKTOP-ABC\\SQLEXPRESS;Database=CourseHubDb;Trusted_Connection=True;TrustServerCertificate=True;"
  }
}
```

**Note:** In JSON, a backslash must be written as `\\`.

Replace the server and database names with your own.

---

## 9. Register DbContext in Program.cs

To use DbContext in our application, we must register it in `Program.cs`.

```csharp
using Microsoft.EntityFrameworkCore;

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("Default")));
```

### Understanding the code

- `AddDbContext()` — registers DbContext in the application's Dependency Injection container.
- `UseSqlServer()` — tells EF Core to use SQL Server.
- `GetConnectionString("Default")` — reads the connection string named `Default` from `appsettings.json`.

### Connection Flow

```text
appsettings.json
(Connection String)
        |
        v
   Program.cs
 (AddDbContext)
        |
        v
   AppDbContext
        |
        v
    SQL Server
```

**Important:** The connection string name in `Program.cs` must match the name in `appsettings.json`.

---

## 10. Important Fluent API Methods

| Method | Purpose |
|---|---|
| `HasKey()` | Configures Primary Key. |
| `HasOne()` | Defines a relationship with one entity. |
| `WithMany()` | Defines the many side of a relationship. |
| `HasForeignKey()` | Configures Foreign Key. |
| `OnDelete()` | Configures delete behavior. |
