# Lab 4 – Student and Subject Management Web API

## Aim

Develop an ASP.NET Core Web API for Student and Subject Management using in-memory storage with `List<T>`.

The API should allow users to:

- View all students.
- View a student by ID.
- View subjects of a particular student.
- Add, update, and delete students.
- Add, update, and delete subjects.

---

# 1. Introduction

In this lab, we will create a Web API using ASP.NET Core.

We will use two models:

1. **Student:** Stores student details.
2. **Subject:** Stores subject details such as subject name and marks.

We will use `List<Student>` to store student records in memory.

**What is in-memory storage?**

In-memory storage means that data is stored temporarily in the application's memory instead of a database.

For example:

```csharp
List<Student> students = new List<Student>();
```

The data will be available while the application is running. When the application stops, the data added during execution will be lost.

---

# 2. Project Setup

## Step 1: Create an ASP.NET Core Web API Project

1. Open Visual Studio.
2. Select **Create a new project**.
3. Select **ASP.NET Core Web API**.
4. Enter the project name: `Lab4`.
5. Select the required .NET version.
6. Select the **Use controllers** option.
7. Click Create.

## Step 2: Install the Scalar Package

We will use Scalar to test our Web API endpoints.

**What is Scalar?**

Scalar is an API documentation and testing interface. It allows us to view API endpoints and send GET, POST, PUT, and DELETE requests without creating a separate frontend application.

Install the package using either method.

**Method 1: NuGet Package Manager**

1. Right-click the project.
2. Select Manage NuGet Packages.
3. Search for `Scalar.AspNetCore`.
4. Install the package.

**Method 2: Package Manager Console**

Run:

```powershell
Install-Package Scalar.AspNetCore
```

Or use the .NET CLI:

```bash
dotnet add package Scalar.AspNetCore
```

---

# 3. Project Structure

Create the following folders and files:

```text
Lab4
│
├── Controllers
│   └── StudentController.cs
│
├── Models
│   ├── Student.cs
│   └── Subject.cs
│
├── Program.cs
└── Lab4.csproj
```

**Explanation:**

- `Models`: Contains the Student and Subject classes.
- `Controllers`: Contains the API endpoints.
- `Program.cs`: Configures and runs the Web API application.

---

# 4. Create Models

Models define the structure of the data that our API will use.

## A. Student Model

Create `Student.cs` inside the Models folder.

```csharp
namespace Lab4.Models
{
    public class Student
    {
        public int Id { get; set; }

        public string Name { get; set; }

        public List<Subject> Subjects { get; set; }
    }
}
```

### Explanation

| Property | Description |
|---|---|
| Id | Stores the student ID. |
| Name | Stores the student name. |
| Subjects | Stores the list of subjects belonging to the student. |

**Important:** A student can have multiple subjects. Therefore, we use `List<Subject>`.

## B. Subject Model

Create `Subject.cs` inside the Models folder.

```csharp
namespace Lab4.Models
{
    public class Subject
    {
        public int SubjectId { get; set; }

        public string SubjectName { get; set; }

        public int Marks { get; set; }
    }
}
```

### Explanation

| Property | Description |
|---|---|
| SubjectId | Stores the subject ID. |
| SubjectName | Stores the subject name. |
| Marks | Stores the marks obtained in the subject. |

---

# 5. Create Student Controller

Create `StudentController.cs` inside the Controllers folder.

The controller contains all the API endpoints for managing students and their subjects.

## Complete StudentController.cs Code

```csharp
using Lab4.Models;
using Microsoft.AspNetCore.Mvc;

namespace Lab4.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class StudentController : ControllerBase
    {
        // In-memory list containing sample student records
        private static readonly List<Student> students = new()
        {
            new Student()
            {
                Id = 1,
                Name = "Sakshi",
                Subjects = new List<Subject>
                {
                    new Subject { SubjectName = "DBMS-I", Marks = 98 },
                    new Subject { SubjectName = "DBMS-II", Marks = 98 }
                }
            },

            new Student()
            {
                Id = 2,
                Name = "Lipsa",
                Subjects = new List<Subject>
                {
                    new Subject { SubjectName = "Java", Marks = 98 },
                    new Subject { SubjectName = "JavaScripts", Marks = 98 }
                }
            },

            new Student()
            {
                Id = 3,
                Name = "Daxa",
                Subjects = new List<Subject>
                {
                    new Subject { SubjectName = "C", Marks = 98 },
                    new Subject { SubjectName = "C#", Marks = 98 }
                }
            }
        };

        // 1. GET: Fetch all students
        [HttpGet]
        public ActionResult<List<Student>> GetAllStudent()
        {
            return Ok(students);
        }

        // 2. GET: Fetch student by ID
        [HttpGet("{id}")]
        public ActionResult<Student> GetStudentById(int id)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            return Ok(student);
        }

        // 3. GET: Fetch subjects of a student
        [HttpGet("{id}/subjects")]
        public ActionResult<List<Subject>> GetStudentSubjects(int id)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            return Ok(student.Subjects);
        }

        // 4. POST: Add a new student
        [HttpPost]
        public ActionResult<Student> AddStudent(Student student)
        {
            var existingstudent = students.FirstOrDefault(
                s => s.Id == student.Id
            );

            if (existingstudent != null)
            {
                return BadRequest("Student ID already exists.");
            }

            students.Add(student);

            return Ok(student);
        }

        // 5. PUT: Update student details
        [HttpPut("{id}")]
        public ActionResult<Student> UpdateStudent(int id, Student student)
        {
            // Find student using ID from the URL
            var existingstudent = students.FirstOrDefault(s => s.Id == id);

            if (existingstudent == null)
            {
                return NotFound("Student not found.");
            }

            existingstudent.Name = student.Name;
            existingstudent.Subjects = student.Subjects;

            return Ok(existingstudent);
        }

        // 6. DELETE: Delete a student
        [HttpDelete("{id}")]
        public IActionResult DeleteStudent(int id)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            students.Remove(student);

            return Ok("Student deleted successfully");
        }

        // 7. POST: Add a subject to a student
        [HttpPost("{id}/subjects")]
        public IActionResult AddSubject(int id, Subject subject)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            student.Subjects.Add(subject);

            return Ok(student);
        }

        // 8. PUT: Update a subject
        [HttpPut("{id}/subjects/{subjectName}")]
        public IActionResult UpdateSubject(
            int id,
            string subjectName,
            Subject subject)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            var existingSubject = student.Subjects.FirstOrDefault(
                s => s.SubjectName == subjectName
            );

            if (existingSubject == null)
            {
                return NotFound("Subject not found");
            }

            existingSubject.SubjectName = subject.SubjectName;
            existingSubject.Marks = subject.Marks;

            return Ok(existingSubject);
        }

        // 9. DELETE: Delete a subject
        [HttpDelete("{id}/subjects/{subjectName}")]
        public IActionResult DeleteSubject(int id, string subjectName)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            var subject = student.Subjects.FirstOrDefault(
                s => s.SubjectName == subjectName
            );

            if (subject == null)
            {
                return NotFound("Subject not found");
            }

            student.Subjects.Remove(subject);

            return Ok("Subject deleted successfully");
        }
    }
}
```

---

# 6. Understanding the Controller

## A. Route Attribute

```csharp
[Route("api/[controller]")]
[ApiController]
public class StudentController : ControllerBase
```

**Explanation:**

- `[Route("api/[controller]")]` defines the base URL of the controller.
- `[controller]` is replaced with the controller name without the word `Controller`.
- Therefore, the base URL becomes `api/Student`.
- `[ApiController]` enables API-specific behavior such as automatic request validation.
- `ControllerBase` provides methods such as `Ok()`, `NotFound()` and `BadRequest()`.

## B. Static List

```csharp
private static readonly List<Student> students = new()
{
    // Sample student records
};
```

**Explanation:**

- `List<Student>` stores multiple student objects.
- `static` means the list is shared by the controller instances within the application.
- `readonly` prevents assigning a different list to this field.
- Three sample students are added when the application starts.

---

# 7. Configure Program.cs

Open `Program.cs` and use the following code.

```csharp
using Scalar.AspNetCore;

namespace Lab4
{
    public class Program
    {
        public static void Main(string[] args)
        {
            var builder = WebApplication.CreateBuilder(args);

            // Register controller services
            builder.Services.AddControllers();

            // Register OpenAPI services
            builder.Services.AddOpenApi();

            var app = builder.Build();

            if (app.Environment.IsDevelopment())
            {
                // Generate OpenAPI documentation
                app.MapOpenApi();

                // CHANGE: Map Scalar UI to /scalar
                app.MapScalarApiReference("/scalar");
            }

            app.UseHttpsRedirection();

            app.UseAuthorization();

            app.MapControllers();

            app.Run();
        }
    }
}
```

**Remember:** `AddOpenApi()` registers OpenAPI document services, `MapOpenApi()` exposes the OpenAPI document, and `MapScalarApiReference()` exposes the Scalar interface.

---

# 8. Test API Endpoints in Scalar

The following table shows all the available endpoints.

| No. | HTTP Method | Endpoint | Purpose |
|---|---|---|---|
| 1 | GET | `/api/Student` | Get all students |
| 2 | GET | `/api/Student/{id}` | Get student by ID |
| 3 | GET | `/api/Student/{id}/subjects` | Get subjects of a student |
| 4 | POST | `/api/Student` | Add a student |
| 5 | PUT | `/api/Student/{id}` | Update a student |
| 6 | DELETE | `/api/Student/{id}` | Delete a student |
| 7 | POST | `/api/Student/{id}/subjects` | Add a subject |
| 8 | PUT | `/api/Student/{id}/subjects/{subjectName}` | Update a subject |
| 9 | DELETE | `/api/Student/{id}/subjects/{subjectName}` | Delete a subject |

---

# 9. Understanding HTTP Status Codes

| Status Code | Meaning | When It Is Used |
|---|---|---|
| 200 | OK | Request completed successfully |
| 400 | Bad Request | Student ID already exists |
| 404 | Not Found | Student or subject does not exist |

Examples:

```csharp
return Ok(students);
```

Returns status code 200.

```csharp
return BadRequest("Student ID already exists.");
```

Returns status code 400.

```csharp
return NotFound("Student not found");
```

Returns status code 404.

---
