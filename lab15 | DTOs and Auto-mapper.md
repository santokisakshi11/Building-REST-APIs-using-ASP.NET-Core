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

## 3. Difference between Entity Model and DTO

This is one of the most important concepts in this lab.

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

### Step 1: Install AutoMapper
```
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
            CreateMap<User, UserDTO>(); //Entity to DTO
            CreateMap<UserDTO, USer>(); //DTO to Entity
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
---

## 8. Implement CRUD using DTO and AutoMapper

### A. GET – Get All Users

```csharp
[HttpGet]
public async Task<IActionResult> GetAll()
{
    var users = await _context.Users.ToListAsync();

    var userDTO = _mapper.Map<List<UserDTO>>(users);  //Converts the list of User entities into a list of UserDTO objects.

    return Ok(userDTO);
}
```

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

### C. POST – Add a New User

For adding a user, we need to receive data from the frontend.

Add this mapping inside MappingProfile:

```csharp
CreateMap<UserCreateDTO, User>();
```

Now POST:

```csharp
[HttpPost]
public async Task<IActionResult> Create(UserCreateDTO dto)
{
    var user = _mapper.Map<User>(dto);  //Converts incoming DTO data into a User entity.

    _context.Users.Add(user);

    await _context.SaveChangesAsync();

    var result = _mapper.Map<UserDTO>(user);  //Converts the saved entity into a response DTO.

    return Ok(result);
}
```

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

## 10. Difference Between DTO and AutoMapper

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
