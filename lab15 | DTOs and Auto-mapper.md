# DTO and AutoMapper in .NET Web API – Complete Explanation

This document explains DTO and AutoMapper from the basics, with simple examples, practical implementation in an ASP.NET Core Web API project, CRUD operations, common errors, and viva questions.


---

# 1. What is DTO?

DTO stands for **Data Transfer Object**.

A DTO is a simple class used to transfer data between different layers or between the client and the API.

In simple words:

**DTO decides which data should be sent to the client and which data should be received from the client.**

Let's understand with an example.

Suppose you have a Student table in your database.

Your Student entity looks like this:

```csharp
public class Student
{
    public int StudentId { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }

    public string Password { get; set; }

    public int RoleId { get; set; }

    public bool IsActive { get; set; }
}
```

Suppose a student logs in to your application. Your API fetches the student information from the database.

Without DTO, your API might return:

```json
{
    "studentId": 1,
    "name": "Sakshi",
    "email": "sakshi@gmail.com",
    "password": "123456",
    "roleId": 2,
    "isActive": true
}
```

**Problem:** Why should the API send the password to the frontend?

The frontend does not need the password to display the student's profile. This creates a security problem.

## Solution: Use DTO

Create a separate class called `StudentDTO`.

```csharp
public class StudentDTO
{
    public int StudentId { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }

    public int RoleId { get; set; }
}
```

Now the API returns only the required information:

```json
{
    "studentId": 1,
    "name": "Sakshi",
    "email": "sakshi@gmail.com",
    "roleId": 2
}
```

The password is not included in the DTO, so it is not exposed in the API response.

**Remember:** Entity represents database data, whereas DTO represents the data that we want to transfer.

---

# 2. Why do we need DTO?

There are several reasons to use DTO in Web API.

### 1. Security

We can hide sensitive information such as:
- Password
- Security tokens
- Internal database information

### 2. Data control

We can decide which properties should be sent to the frontend.

For example, the database contains 10 columns, but the frontend needs only 4 columns. We can create a DTO containing those 4 properties.

### 3. Separation of concerns

DTO separates database entities from API request and response structures.

If we change the database entity, we don't necessarily need to change the API response.

### 4. Validation

We can apply validation rules to DTO properties.

Example:

```csharp
using System.ComponentModel.DataAnnotations;

public class StudentDTO
{
    public int StudentId { get; set; }

    [Required]
    public string Name { get; set; }

    [Required]
    [EmailAddress]
    public string Email { get; set; }
}
```

- `[Required]` means the field cannot be empty.
- `[EmailAddress]` checks whether the email format is valid.

### 5. Reduce unnecessary data

We transfer only the required information instead of sending the entire database entity.

---

# 3. Difference between Entity Model and DTO

| Entity Model | DTO |
|---|---|
| Represents database table | Represents transferred data |
| Used by Entity Framework Core | Used for API requests and responses |
| Contains database-related properties | Contains only required properties |
| Used for database operations | Used for data communication |
| Can contain navigation properties | Usually contains only required data |

### Example

**Student Entity (Database):**

`StudentId | Name | Email | Password | RoleId | IsActive`

**Student DTO (API Response):**

`StudentId | Name | Email | RoleId`

DTO controls what information is transferred to the frontend.

---

# 4. Types of DTO

DTOs can be created according to the operation being performed.

For example, suppose we have a Student module.

## 1. Create DTO

Used when inserting a new student.

```csharp
public class StudentCreateDTO
{
    public string Name { get; set; }

    public string Email { get; set; }

    public string Password { get; set; }

    public int RoleId { get; set; }
}
```

Notice that we don't need `StudentId` because the database generates it.

## 2. Read DTO

Used when displaying student information.

```csharp
public class StudentReadDTO
{
    public int StudentId { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }

    public int RoleId { get; set; }
}
```

Notice that we don't include Password.

## 3. Update DTO

Used when updating student information.

```csharp
public class StudentUpdateDTO
{
    public string Name { get; set; }

    public string Email { get; set; }

    public int RoleId { get; set; }
}
```

These are common DTO design patterns. You don't have to create all three every time. For Lab 15, you may use one DTO per model if that is what your lab manual specifies.

---

# 5. What is AutoMapper?

AutoMapper is a library in .NET that automatically copies data from one object to another object.

For example, suppose you have two classes.

**User Entity:**

```csharp
public class User
{
    public int UserId { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }

    public string Password { get; set; }

    public int RoleId { get; set; }

    public bool IsActive { get; set; }
}
```

**User DTO:**

```csharp
public class UserDTO
{
    public int UserId { get; set; }

    public string Name { get; set; }

    public string Email { get; set; }

    public int RoleId { get; set; }

    public bool IsActive { get; set; }
}
```

Now suppose you want to copy information from the User entity into UserDTO.

## Without AutoMapper

You have to manually copy each property:

```csharp
UserDTO dto = new UserDTO();

dto.UserId = user.UserId;
dto.Name = user.Name;
dto.Email = user.Email;
dto.RoleId = user.RoleId;
dto.IsActive = user.IsActive;
```

Imagine you have 20 properties and 10 controllers. Writing this repeatedly takes time.

## With AutoMapper

You can write:

```csharp
UserDTO dto = _mapper.Map<UserDTO>(user);
```

AutoMapper automatically copies the matching properties from the User object into the UserDTO object.

**Important:** AutoMapper reduces manual property assignment. It does not create DTO classes automatically. We still have to create DTOs ourselves.

---

# 6. How does AutoMapper work?

AutoMapper works using three main things:

1. Source object
2. Destination object
3. Mapping configuration

Let's understand the flow.

```text
Step 1: Source Object
        User Entity
        UserId, Name, Email, Password, RoleId
                    |
                    v
Step 2: AutoMapper
        MappingProfile configuration
        CreateMap<User, UserDTO>()
                    |
                    v
Step 3: Destination Object
        UserDTO
        UserId, Name, Email, RoleId
```

AutoMapper copies matching properties and ignores properties that do not exist in the destination by default.

## How does it identify properties?

AutoMapper matches properties by:
- Property name
- Compatible property type

For example:

| Source (User) | Destination (UserDTO) |
|---|---|
| UserId | UserId |
| Name | Name |
| Email | Email |
| Password | Not available |
| RoleId | RoleId |
| IsActive | IsActive |

Because Password is not present in UserDTO, it is not copied.

---

# 7. Implement DTO and AutoMapper in ASP.NET Core Web API

Now let's perform the practical implementation.

We will use a typical Lab 6 Web API project structure.

## Step 1: Install AutoMapper

Open Visual Studio:

1. Right-click your project.
2. Select **Manage NuGet Packages**.
3. Search for `AutoMapper`.
4. Install a version compatible with your project.

Or use Package Manager Console:

```powershell
Install-Package AutoMapper
```

**Important:** For AutoMapper 13 and later, dependency injection support is included in the main AutoMapper package. Avoid installing the old `AutoMapper.Extensions.Microsoft.DependencyInjection` package alongside it.

## Step 2: Create a DTO folder

Inside your project, create a folder named `DTO`.

Your structure should look like:

```text
Lab6
│
├── Controllers
│   └── UserController.cs
│
├── Data
│   └── AppDbContext.cs
│
├── Models
│   └── User.cs
│
├── DTO
│   └── UserDTO.cs
│
├── Profiles
│   └── MappingProfile.cs
│
├── Program.cs
└── appsettings.json
```

## Step 3: Create UserDTO.cs

Inside the DTO folder, create `UserDTO.cs`.

```csharp
namespace Lab6.DTO
{
    public class UserDTO
    {
        public int UserId { get; set; }

        public string Name { get; set; }

        public string Email { get; set; }

        public int RoleId { get; set; }

        public bool IsActive { get; set; }
    }
}
```

### Explanation

- `UserId`: Identifies the user.
- `Name`: Stores the user's name.
- `Email`: Stores the user's email.
- `RoleId`: Identifies the user's role.
- `IsActive`: Shows whether the user is active.

We have not included Password because we don't want to expose it in the response.

## Step 4: Create MappingProfile.cs

Inside the Profiles folder, create `MappingProfile.cs`.

```csharp
using AutoMapper;
using Lab6.Models;
using Lab6.DTO;

namespace Lab6.Profiles
{
    public class MappingProfile : Profile
    {
        public MappingProfile()
        {
            CreateMap<User, UserDTO>();
        }
    }
}
```

### Understand each line

**1. `using AutoMapper;`**

Imports the AutoMapper library.

**2. `public class MappingProfile : Profile`**

Creates a mapping configuration class. `Profile` is a class provided by AutoMapper.

**3. `CreateMap<User, UserDTO>();`**

This tells AutoMapper:
- Source: `User`
- Destination: `UserDTO`

Whenever AutoMapper needs to convert a User entity into
