# Lab 15 | DTOs and AutoMapper

## Aim

To decouple API contracts from database entities by creating Data Transfer Objects (DTOs), configuring AutoMapper profiles and refactoring CRUD controller actions to use `IMapper`.

---

## 1. What is DTO?

DTO stands for **Data Transfer Object**.

A DTO is a simple C# class used to transfer data between different layers or between the client and the API.

In simple words:

**DTO decides which data should be sent to the client and which data should be received from the client.**

Let's understand with an example.

Suppose we have a Student table in our database.

### Student Entity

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

Suppose a student logs in to our application. The API fetches student information from the database.

Without DTO, the API might return:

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

### What is the problem?

Why should the API send the password to the frontend?

The frontend does not need the password to display the student's profile.

This can create a security problem.

### Solution: Use DTO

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

Notice that the Password property is not included in the DTO.

**Remember:**
- Entity represents database data.
- DTO represents the data that we want to transfer.

---

## 2. Why do we need DTO?

There are several reasons to use DTO in Web API.

### A. Security

We can hide sensitive information such as:

- Password
- Security tokens
- Internal database information

### B. Data Control

We can decide which properties should be sent to the frontend.

For example, the database contains 10 columns, but the frontend needs only 4 columns.

We can create a DTO containing only those 4 properties.

### C. Separation of Concerns

DTO separates database entities from API request and response structures.

If we change the database entity, we don't necessarily need to change the API response.

### D. Validation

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

### E. Reduce Unnecessary Data

We transfer only the required information instead of sending the entire database entity.

---

## 3. Difference between Entity Model and DTO

This is one of the most important concepts in this lab.

### A. What is an Entity?

An **Entity** is a class that Entity Framework Core maps to a database table.

For example, the `User` class represents the `Users` table.

It contains properties that represent the database structure.

### B. What is DTO?

A **DTO (Data Transfer Object)** is a class that contains only the required properties that we want to transfer between the API and frontend.

It does not need to contain all the properties of the database entity.

### Visual Representation

Suppose our database contains the following User entity:

**User Entity (Database)**

```text
-----------------------------------------
| UserId | Name | Email | Password      |
| RoleId | IsActive | CreatedAt         |
-----------------------------------------
```

But the frontend only needs the following information:

**User DTO (API Response)**

```text
-----------------------------------------
| UserId | Name | Email | RoleId        |
-----------------------------------------
```

### Entity vs DTO Diagram

```text
          DATABASE
              |
              v
       +---------------+
       |  User Entity  |
       +---------------+
       | UserId        |
       | Name          |
       | Email         |
       | Password      |
       | RoleId        |
       | IsActive      |
       +---------------+
              |
              | Mapping
              v
       +---------------+
       |    UserDTO    |
       +---------------+
       | UserId        |
       | Name          |
       | Email         |
       | RoleId        |
       +---------------+
              |
              v
         FRONTEND
```

### Difference Table

| Entity Model | DTO |
|---|---|
| Represents database table. | Represents transferred data. |
| Used by Entity Framework Core. | Used for API requests and responses. |
| Contains database-related properties. | Contains only required properties. |
| Used for database operations. | Used for data communication. |
| Can contain navigation properties. | Usually contains only required data. |

**Remember:**

Entity = Database Structure

DTO = Data Transfer Structure

---

## 4. Types of DTO

DTOs can be created according to the operation being performed.

For example, suppose we have a Student module.

### A. Create DTO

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

### B. Read DTO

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

### C. Update DTO

Used when updating student information.

```csharp
public class StudentUpdateDTO
{
    public string Name { get; set; }

    public string Email { get; set; }

    public int RoleId { get; set; }
}
```

**Remember:**

- Create DTO → Used for inserting data.
- Read DTO → Used for displaying data.
- Update DTO → Used for updating data.

These are common DTO design patterns. We don't have to create all three every time. In this lab, we can use one DTO per model as specified in our implementation.

---

## 5. What is AutoMapper?

AutoMapper is a library in .NET that automatically copies data from one object to another object.

For example, suppose we have two classes.

### User Entity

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

### User DTO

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

Now suppose we want to copy information from the User entity into UserDTO.

### A. Without AutoMapper

We have to manually copy each property.

```csharp
UserDTO dto = new UserDTO();

dto.UserId = user.UserId;
dto.Name = user.Name;
dto.Email = user.Email;
dto.RoleId = user.RoleId;
dto.IsActive = user.IsActive;
```

Imagine we have 20 properties and 10 controllers.

Writing this repeatedly takes time.

### B. With AutoMapper

We can simply write:

```csharp
UserDTO dto = _mapper.Map<UserDTO>(user);
```

That's it!

AutoMapper automatically copies the matching properties from the User object into the UserDTO object.

**Important:** AutoMapper reduces manual property assignment. It does not create DTO classes automatically. We still have to create DTOs ourselves.

---

## 6. How does AutoMapper work?

AutoMapper works using three main things:

1. Source Object
2. Destination Object
3. Mapping Configuration

### A. Source Object

The object from which we want to copy data.

Example: `User`

### B. Destination Object

The object into which we want to copy data.

Example: `UserDTO`

### C. Mapping Configuration

Defines how one object should be converted into another object.

Example:

```csharp
CreateMap<User, UserDTO>();
```

### AutoMapper Working Diagram

```text
       STEP 1
    SOURCE OBJECT
       User Entity
           |
           |
           v
       STEP 2
      AUTOMAPPER
    MappingProfile
 CreateMap<User, UserDTO>()
           |
           |
           v
       STEP 3
  DESTINATION OBJECT
        UserDTO
```

### How does AutoMapper identify properties?

AutoMapper matches properties using:

- Property name.
- Compatible property type.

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

By default, AutoMapper ignores source properties that do not have a matching destination property.

---

## 7. Implement DTO and AutoMapper in ASP.NET Core Web API

Now let's perform the practical implementation.

We will use our Lab 6 Web API project.

### Step 1: Install AutoMapper

Open Visual Studio:

1. Right-click your project.
2. Select Manage NuGet Packages.
3. Search for `AutoMapper`.
4. Install a version compatible with your project.

Or use Package Manager Console:

```powershell
Install-Package AutoMapper
```

**Important:**

For AutoMapper 13 and later, dependency injection support is included in the main AutoMapper package.

Avoid installing the old `AutoMapper.Extensions.Microsoft.DependencyInjection` package alongside it.

### Step 2: Create DTO and Profiles Folders

Inside your project, create two folders:

1. `DTO`
2. `Profiles`

### Project Folder Structure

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

### Step 3: Create UserDTO.cs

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

### Understanding the properties

- `UserId`: Identifies the user.
- `Name`: Stores the user's name.
- `Email`: Stores the user's email.
- `RoleId`: Identifies the user's role.
- `IsActive`: Shows whether the user is active.

We have not included Password because we don't want to expose it in the response.

### Step 4: Create MappingProfile.cs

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

### Understanding the code

**1. `using AutoMapper;`**

Imports the AutoMapper library.

**2. `public class MappingProfile : Profile`**

Creates a mapping configuration class.

`Profile` is a class provided by AutoMapper.

**3. `CreateMap<User, UserDTO>();`**

This is the most important line.

It tells AutoMapper:

- Source: `User`
- Destination: `UserDTO`

Whenever AutoMapper needs to convert a User entity into UserDTO, it will use this configuration.

### What is ReverseMap()?

Suppose we also want to convert UserDTO into User.

We can write:

```csharp
CreateMap<User, UserDTO>().ReverseMap();
```

`ReverseMap()` allows mapping in both directions.

Without ReverseMap:

```csharp
CreateMap<User, UserDTO>();
```

Only User → UserDTO is configured.

With ReverseMap:

```csharp
CreateMap<User, UserDTO>().ReverseMap();
```

Both User → UserDTO and UserDTO → User are configured.

**Caution:** ReverseMap does not automatically make every property appropriate for input or output. Sensitive fields such as Password should be handled separately.

### Step 5: Register AutoMapper in Program.cs

Open your `Program.cs`.

Add the following using statements:

```csharp
using AutoMapper;
using Lab6.Profiles;
```

Inside `builder.Services`, register AutoMapper:

```csharp
builder.Services.AddAutoMapper(typeof(MappingProfile));
```

### Example

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(
        builder.Configuration.GetConnectionString("Default")));

builder.Services.AddAutoMapper(typeof(MappingProfile));

var app = builder.Build();
```

### Why do we register AutoMapper?

ASP.NET Core uses Dependency Injection (DI).

Registration tells the application that AutoMapper is available and can be injected into controllers.

Without registration, ASP.NET Core will not be able to resolve `IMapper` through its dependency injection container.

### Step 6: Use AutoMapper in UserController

Now we will use AutoMapper in our controller.

First, inject `IMapper`.

```csharp
using AutoMapper;
using Lab6.Data;
using Lab6.Models;
using Lab6.DTO;
using Microsoft.AspNetCore.Mvc;
using Microsoft.EntityFrameworkCore;

namespace Lab6.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class UserController : ControllerBase
    {
        private readonly AppDbContext _context;
        private readonly IMapper _mapper;

        public UserController(AppDbContext context, IMapper mapper)
        {
            _context = context;
            _mapper = mapper;
        }
    }
}
```

### Understanding the constructor

**1. IMapper variable**

```csharp
private readonly IMapper _mapper;
```

Creates a variable to use AutoMapper.

**2. Constructor parameter**

```csharp
IMapper mapper
```

Receives AutoMapper through Dependency Injection.

**3. Assignment**

```csharp
_mapper = mapper;
```

Stores the injected object so that we can use it throughout the controller.

Now let's implement CRUD operations.

---

## 8. Implement CRUD using DTO and AutoMapper

### A. GET – Get All Users

```csharp
[HttpGet]
public async Task<IActionResult> GetAll()
{
    var users = await _context.Users.ToListAsync();

    var userDTO = _mapper.Map<List<UserDTO>>(users);

    return Ok(userDTO);
}
```

### Explanation

**Step 1:**

```csharp
var users = await _context.Users.ToListAsync();
```

Fetches all users from the database.

**Step 2:**

```csharp
var userDTO = _mapper.Map<List<UserDTO>>(users);
```

Converts the list of User entities into a list of UserDTO objects.

**Step 3:**

```csharp
return Ok(userDTO);
```

Returns the DTO list as an HTTP 200 response.

### B. GET – Get User By ID

```csharp
[HttpGet("{id}")]
public async Task<IActionResult> GetById(int id)
{
    var user = await _context.Users.FindAsync(id);

    if (user == null)
    {
        return NotFound();
    }

    var userDTO = _mapper.Map<UserDTO>(user);

    return Ok(userDTO);
}
```

### Explanation

1. Find the user using the ID.
2. Check whether the user exists.
3. Convert User into UserDTO.
4. Return the DTO.

### C. POST – Add a New User

For adding a user, we need to receive data from the frontend.

For demonstration, we can use a separate `UserCreateDTO`.

```csharp
public class UserCreateDTO
{
    public string Name { get; set; }

    public string Email { get; set; }

    public string Password { get; set; }

    public int RoleId { get; set; }
}
```

Add this mapping inside MappingProfile:

```csharp
CreateMap<UserCreateDTO, User>();
```

Now POST:

```csharp
[HttpPost]
public async Task<IActionResult> Create(UserCreateDTO dto)
{
    var user = _mapper.Map<User>(dto);

    _context.Users.Add(user);

    await _context.SaveChangesAsync();

    var result = _mapper.Map<UserDTO>(user);

    return Ok(result);
}
```

### Explanation

**1. Convert DTO into Entity**

```csharp
var user = _mapper.Map<User>(dto);
```

Converts incoming DTO data into a User entity.

**2. Add user**

```csharp
_context.Users.Add(user);
```

Adds the user to the database context.

**3. Save changes**

```csharp
await _context.SaveChangesAsync();
```

Saves the changes to the database.

**4. Convert Entity into DTO**

```csharp
var result = _mapper.Map<UserDTO>(user);
```

Converts the saved entity into a response DTO.

**Important Security Note:**

In a real login system, never store a plain-text password. Hash it using a suitable password-hashing mechanism before saving it. AutoMapper does not provide password security.

### D. PUT – Update User

```csharp
[HttpPut("{id}")]
public async Task<IActionResult> Update(int id, UserCreateDTO dto)
{
    var user = await _context.Users.FindAsync(id);

    if (user == null)
    {
        return NotFound();
    }

    _mapper.Map(dto, user);

    await _context.SaveChangesAsync();

    var result = _mapper.Map<UserDTO>(user);

    return Ok(result);
}
```

### Explanation

**1. Find the existing user**

```csharp
var user = await _context.Users.FindAsync(id);
```

Finds the user using the given ID.

**2. Check user**

```csharp
if (user == null)
{
    return NotFound();
}
```

If the user does not exist, return 404 Not Found.

**3. Map DTO into existing Entity**

```csharp
_mapper.Map(dto, user);
```

Copies matching properties from DTO into the existing User entity.

Notice that we are not creating a new User object. We are updating the existing object.

**4. Save changes**

```csharp
await _context.SaveChangesAsync();
```

Saves the updated information.

**5. Return DTO**

```csharp
var result = _mapper.Map<UserDTO>(user);
```

Converts the updated entity into a response DTO.

For a real application, use a dedicated update DTO and validate which fields the client is allowed to change.

### E. DELETE – Delete User

```csharp
[HttpDelete("{id}")]
public async Task<IActionResult> Delete(int id)
{
    var user = await _context.Users.FindAsync(id);

    if (user == null)
    {
        return NotFound();
    }

    _context.Users.Remove(user);

    await _context.SaveChangesAsync();

    return Ok("User deleted successfully");
}
```

Here AutoMapper is not required because we are not transferring entity data into a DTO.

**Remember:** AutoMapper is useful wherever object-to-object mapping is needed. It is not compulsory in every CRUD operation.

---

## 9. Important AutoMapper Methods

These two methods are very important for practical work and viva.

### A. Map to a New Object

```csharp
var dto = _mapper.Map<UserDTO>(user);
```

Meaning:

- Takes an existing User object.
- Creates a new UserDTO object.
- Copies matching properties.

Use it when you want to convert an Entity into a DTO.

### B. Map into an Existing Object

```csharp
_mapper.Map(dto, user);
```

Meaning:

- Takes the DTO as the source.
- Takes the existing User entity as the destination.
- Updates matching properties in that entity.

Use it when you want to update an existing database record.

### Difference

| Method | Purpose |
|---|---|
| `_mapper.Map<UserDTO>(user)` | Create a new DTO |
| `_mapper.Map<User>(dto)` | Create a new Entity |
| `_mapper.Map(dto, user)` | Update an existing Entity |

---

## 10. Test in Scalar

After implementing everything:

1. Build your project.
2. Run your Web API.
3. Open Scalar.
4. Find the User endpoints.
5. Execute GET, POST, PUT and DELETE.

### Expected GET Response

```json
[
  {
    "userId": 1,
    "name": "Sakshi",
    "email": "sakshi@gmail.com",
    "roleId": 2,
    "isActive": true
  }
]
```

Notice that Password is not returned.

**Expected Result:** Your API returns DTO data instead of directly returning the database entity.

---

## 11. Common Errors in AutoMapper

A common error is:

```text
System.MissingMethodException:
Method not found:
Void AutoMapper.MapperConfiguration..ctor(
AutoMapper.MapperConfigurationExpression)
```

Let's understand some common reasons.

| Error | Possible Solution |
|---|---|
| MissingMethodException | Check AutoMapper package version conflicts. |
| Unable to resolve IMapper | Register AutoMapper in Program.cs. |
| Missing type map configuration | Add CreateMap in MappingProfile. |
| Namespace not found | Check using statements. |
| Properties not mapped | Check property names and types. |
| Null reference exception | Check whether the database entity exists. |

### Fixing MissingMethodException

For AutoMapper 13 or later:

1. Keep the `AutoMapper` package.
2. Remove the old `AutoMapper.Extensions.Microsoft.DependencyInjection` package if installed.
3. Check whether multiple AutoMapper versions are referenced.
4. Clean and rebuild your project.
5. Register AutoMapper:

```csharp
builder.Services.AddAutoMapper(typeof(MappingProfile));
```

Do not manually create `MapperConfiguration` unless you specifically need manual configuration.

---

## 12. Advantages and Disadvantages

### A. Advantages of DTO

- Improves security.
- Controls API response.
- Separates database and API contracts.
- Supports validation.
- Reduces unnecessary data.

### B. Advantages of AutoMapper

- Reduces manual coding.
- Automatically maps matching properties.
- Supports multiple mapping directions.
- Makes controllers cleaner.
- Helps maintain mappings in one place.

### C. Disadvantages of DTO

- We need to create additional classes.
- Maintaining many DTOs can take time.
- Changes may require updating mappings.

### D. Disadvantages of AutoMapper

- Mapping configuration can be confusing initially.
- Runtime mapping errors can occur.
- For very simple mappings, manual assignment may be easier.
- It can make debugging more difficult because property assignments are not explicitly written in the controller.

---

## 13. Difference Between DTO and AutoMapper

This is one of the most important viva questions.

| DTO | AutoMapper |
|---|---|
| Stands for Data Transfer Object. | A library in .NET. |
| Defines which data should be transferred. | Defines how data should be copied between objects. |
| We create DTO classes manually. | We configure mapping using Profile. |
| Controls API request and response structure. | Converts Entity objects into DTO objects and vice versa. |
| Example: `UserDTO`. | Example: `_mapper.Map<UserDTO>(user)`. |

### Easy Way to Remember

**DTO = What data should be transferred?**

DTO defines which properties should be received or returned by the API.

**AutoMapper = How should data be copied?**

AutoMapper automatically copies matching properties between objects.

---

## 14. Important Viva Questions and Answers

### 1. What is DTO?

DTO stands for Data Transfer Object. It is used to transfer data between the client and server without exposing the complete database entity.

### 2. Why do we use DTO?

We use DTO to improve security, control API responses, separate database entities from API contracts and transfer only required data.

### 3. What is AutoMapper?

AutoMapper is a .NET library that automatically maps properties from one object to another object.

### 4. What is Profile in AutoMapper?

Profile is a class provided by AutoMapper where we define mapping configurations using CreateMap.

### 5. What is CreateMap?

CreateMap defines the source and destination types for mapping.

Example:

```csharp
CreateMap<User, UserDTO>();
```

### 6. What is IMapper?

IMapper is an AutoMapper interface used to perform object mapping inside controllers and other services.

### 7. What is ReverseMap()?

ReverseMap allows mapping in both directions between the source and destination types.

### 8. What is Dependency Injection?

Dependency Injection is a technique in which required objects are provided to a class instead of creating them manually.

### 9. Can we use DTO without AutoMapper?

Yes. We can manually assign properties from an Entity to a DTO. AutoMapper only reduces manual mapping code.

### 10. Does AutoMapper create DTO classes?

No. Developers create DTO classes. AutoMapper only maps data between existing classes.

### 11. Is AutoMapper compulsory
