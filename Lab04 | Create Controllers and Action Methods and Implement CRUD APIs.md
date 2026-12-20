# Lab 4: Create Controllers and Action Methods and Implement CRUD APIs

## 1. Aim

To develop a Student and Subject Management Web API using ASP.NET Core Web API and in-memory `List<T>` storage.

In this practical, we will:

1. Create Student and Subject model classes.
2. Pre-load five sample student records with their subjects.
3. Implement GET APIs to fetch all students, a single student, and subjects of a particular student.
4. Implement POST APIs to add students and subjects.
5. Implement PUT APIs to update students and subjects.
6. Implement DELETE APIs to delete students and subjects.

---

## 2. Practical Statement

Develop a Web API for Student and Subject management using in-memory storage with `List<Student>`.

Implement GET endpoints to fetch:
- All students.
- A single student using student ID.
- Subjects of a particular student.

Pre-load five sample student records.

Extend the Student and Subject Management system by implementing POST, PUT, and DELETE endpoints for managing student and subject records using in-memory `List<T>` storage.

---

## 3. What is an API?

API stands for **Application Programming Interface**.

An API allows two applications to communicate with each other.

For example:

- A frontend application sends a request to the backend.
- The backend processes the request.
- The backend sends a response to the frontend.

In our practical:

- The client sends a request to the Student API.
- The Student Controller receives the request.
- The controller performs the required operation.
- The API returns the requested information or a success message.

### Example

Suppose we want to fetch all students.

The client sends:

`GET /api/Student`

The API returns a list of students in JSON format.

---

## 4. Important Concepts

### 4.1 What is a Controller?

A Controller is a class that handles incoming HTTP requests and sends responses.

In our practical, `StudentController` handles requests related to students and subjects.

```csharp
public class StudentController : ControllerBase
{
}
```

### 4.2 What is an Action Method?

An action method is a method inside a controller that handles a particular API request.

Example:

```csharp
[HttpGet]
public IActionResult GetAllStudent()
{
    return Ok(students);
}
```

This action method returns all students.

### 4.3 What is a Model?

A Model represents the data or structure of an application.

We create two model classes:

1. Student
2. Subject

### 4.4 What is List?

A List is a collection that can store multiple objects.

Example:

```csharp
List<Student> students = new List<Student>();
```

This list can store multiple Student objects.

### 4.5 What is In-Memory Storage?

In-memory storage means storing data temporarily in the application's memory instead of saving it in a database.

In this practical, we use:

```csharp
static List<Student> students = new();
```

**Important:** Data stored in this list is not permanently saved. It can be lost when the application restarts.

### 4.6 What is IActionResult?

`IActionResult` is a return type used by controller action methods.

It allows us to return different HTTP responses.

Common responses:

| Method | Meaning | Status Code |
|---|---|---|
| `Ok()` | Request successful | 200 |
| `CreatedAtAction()` | Resource created | 201 |
| `BadRequest()` | Invalid request | 400 |
| `NotFound()` | Requested data not found | 404 |

### 4.7 What are HTTP Methods?

HTTP methods specify what operation we want to perform on the server.

| HTTP Method | Purpose |
|---|---|
| GET | Retrieve data |
| POST | Add new data |
| PUT | Update existing data |
| DELETE | Delete existing data |

---

## 5. Project Structure

Create the following structure in your ASP.NET Core Web API project:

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
├── appsettings.json
└── Lab4.csproj
```

**Explanation:**

- `Controllers`: Contains controller classes and API action methods.
- `Models`: Contains the data classes.
- `StudentController.cs`: Handles student-related API requests.
- `Student.cs`: Defines student information.
- `Subject.cs`: Defines subject information.
- `Program.cs`: Configures and starts the Web API application.

---

# 6. Implementation

## Step 1: Create Student Model

Create a folder named `Models`.

Inside it, create a class named `Student.cs`.

### Student.cs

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

**1. Id**

```csharp
public int Id { get; set; }
```

Stores the unique ID of a student.

**2. Name**

```csharp
public string Name { get; set; }
```

Stores the student's name.

**3. Subjects**

```csharp
public List<Subject> Subjects { get; set; }
```

Stores multiple Subject objects belonging to one student.

For example, one student can have:

- DBMS
- Java
- C#
- Computer Networks

This is an example of one Student object containing multiple Subject objects.

---

## Step 2: Create Subject Model

Inside the `Models` folder, create a class named `Subject.cs`.

### Subject.cs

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

**1. SubjectId**

Stores the unique ID of a subject.

**2. SubjectName**

Stores the name of the subject.

**3. Marks**

Stores the marks obtained by the student in that subject.

Example:

| SubjectId | SubjectName | Marks |
|---|---|---:|
| 1 | DBMS | 98 |
| 2 | Java | 95 |

---

## Step 3: Create Student Controller

Create a folder named `Controllers`.

Inside it, create a class named `StudentController.cs`.

### StudentController.cs

```csharp
using Lab4.Models;
using Microsoft.AspNetCore.Mvc;

namespace Lab4.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class StudentController : ControllerBase
    {
        static List<Student> students = new()
        {
            new Student()
            {
                Id = 1,
                Name = "Sakshi",
                Subjects = new List<Subject>
                {
                    new Subject { SubjectId = 1, SubjectName = "DBMS-I", Marks = 98 },
                    new Subject { SubjectId = 2, SubjectName = "DBMS-II", Marks = 98 }
                }
            },

            new Student()
            {
                Id = 2,
                Name = "Lipsa",
                Subjects = new List<Subject>
                {
                    new Subject { SubjectId = 1, SubjectName = "Java", Marks = 98 },
                    new Subject { SubjectId = 2, SubjectName = "JavaScript", Marks = 98 }
                }
            },

            new Student()
            {
                Id = 3,
                Name = "Daxa",
                Subjects = new List<Subject>
                {
                    new Subject { SubjectId = 1, SubjectName = "C", Marks = 98 },
                    new Subject { SubjectId = 2, SubjectName = "C#", Marks = 98 }
                }
            },

            new Student()
            {
                Id = 4,
                Name = "Rahul",
                Subjects = new List<Subject>
                {
                    new Subject { SubjectId = 1, SubjectName = "Python", Marks = 88 },
                    new Subject { SubjectId = 2, SubjectName = "DBMS", Marks = 91 }
                }
            },

            new Student()
            {
                Id = 5,
                Name = "Priya",
                Subjects = new List<Subject>
                {
                    new Subject { SubjectId = 1, SubjectName = "HTML", Marks = 93 },
                    new Subject { SubjectId = 2, SubjectName = "JavaScript", Marks = 95 }
                }
            }
        };

        // Get all students
        [HttpGet]
        public IActionResult GetAllStudent()
        {
            return Ok(students);
        }

        // Get student by ID
        [HttpGet("{id}")]
        public IActionResult GetStudentById(int id)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            return Ok(student);
        }

        // Get subjects of a student
        [HttpGet("{id}/subjects")]
        public IActionResult GetStudentSubjects(int id)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            return Ok(student.Subjects);
        }

        // Add a new student
        [HttpPost]
        public IActionResult AddStudent(Student student)
        {
            var existingStudent = students.FirstOrDefault(s => s.Id == student.Id);

            if (existingStudent != null)
            {
                return BadRequest("Student with this ID already exists");
            }

            students.Add(student);

            return CreatedAtAction(
                nameof(GetStudentById),
                new { id = student.Id },
                student
            );
        }

        // Update student
        [HttpPut("{id}")]
        public IActionResult UpdateStudent(int id, Student updatedStudent)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            student.Name = updatedStudent.Name;

            return Ok(student);
        }

        // Delete student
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

        // Add subject to a student
        [HttpPost("{id}/subjects")]
        public IActionResult AddSubject(int id, Subject subject)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            var existingSubject = student.Subjects
                .FirstOrDefault(s => s.SubjectId == subject.SubjectId);

            if (existingSubject != null)
            {
                return BadRequest("Subject with this ID already exists for this student");
            }

            student.Subjects.Add(subject);

            return Ok(student);
        }

        // Update subject
        [HttpPut("{id}/subjects/{subjectId}")]
        public IActionResult UpdateSubject(int id, int subjectId, Subject updatedSubject)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            var subject = student.Subjects
                .FirstOrDefault(s => s.SubjectId == subjectId);

            if (subject == null)
            {
                return NotFound("Subject not found");
            }

            subject.SubjectName = updatedSubject.SubjectName;
            subject.Marks = updatedSubject.Marks;

            return Ok(subject);
        }

        // Delete subject
        [HttpDelete("{id}/subjects/{subjectId}")]
        public IActionResult DeleteSubject(int id, int subjectId)
        {
            var student = students.FirstOrDefault(s => s.Id == id);

            if (student == null)
            {
                return NotFound("Student not found");
            }

            var subject = student.Subjects
                .FirstOrDefault(s => s.SubjectId == subjectId);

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

### Explanation of Controller Code

#### 1. Using Statements

```csharp
using Lab4.Models;
using Microsoft.AspNetCore.Mvc;
```

- `Lab4.Models`: Allows us to use Student and Subject classes.
- `Microsoft.AspNetCore.Mvc`: Provides controller and API-related classes.

#### 2. Route Attribute

```csharp
[Route("api/[controller]")]
```

Defines the URL of the controller.

Here, the controller name is `StudentController`.

ASP.NET Core removes the word `Controller` from the class name.

Therefore, the base URL becomes:

`/api/Student`

#### 3. ApiController Attribute

```csharp
[ApiController]
```

Identifies the class as an API controller and enables API-specific behaviours such as automatic model validation responses.

#### 4. ControllerBase

```csharp
public class StudentController : ControllerBase
```

`ControllerBase` provides methods such as:

- `Ok()`
- `NotFound()`
- `BadRequest()`

These methods help us return HTTP responses.

#### 5. Static List

```csharp
static List<Student> students = new()
```

This creates a static list of Student objects.

**Why static?**

The list belongs to the controller class rather than an individual controller object. It can be accessed by the action methods without creating a separate list for each method.

#### 6. Creating Student Objects

```csharp
new Student()
{
    Id = 1,
    Name = "Sakshi",
    Subjects = new List<Subject>
    {
        new Subject { SubjectId = 1, SubjectName = "DBMS-I", Marks = 98 },
        new Subject { SubjectId = 2, SubjectName = "DBMS-II", Marks = 98 }
    }
}
```

Here:

- We create one Student object.
- We assign its ID.
- We assign its name.
- We create a list of subjects for that student.
- We add two Subject objects to the list.

This is called using a list of objects inside another object.

---

# 7. Understanding GET API Methods

## API 1: Get All Students

```csharp
[HttpGet]
public IActionResult GetAllStudent()
{
    return Ok(students);
}
```

### Explanation

- `[HttpGet]` indicates that this method handles GET requests.
- `GetAllStudent()` is the action method.
- `Ok(students)` returns the complete student list.
- HTTP status code 200 means the request was successful.

**API URL:**

`GET https://localhost:<port>/api/Student`

### Expected Output

```json
[
  {
    "id": 1,
    "name": "Sakshi",
    "subjects": [
      {
        "subjectId": 1,
        "subjectName": "DBMS-I",
        "marks": 98
      },
      {
        "subjectId": 2,
        "subjectName": "DBMS-II",
        "marks": 98
      }
    ]
  },
  {
    "id": 2,
    "name": "Lipsa",
    "subjects": [
      {
        "subjectId": 1,
        "subjectName": "Java",
        "marks": 98
      },
      {
        "subjectId": 2,
        "subjectName": "JavaScript",
        "marks": 98
      }
    ]
  }
]
```

The complete response will contain all five pre-loaded students.

## API 2: Get Student By ID

```csharp
[HttpGet("{id}")]
public IActionResult GetStudentById(int id)
{
    var student = students.FirstOrDefault(s => s.Id == id);

    if (student == null)
    {
        return NotFound("Student not found");
    }

    return Ok(student);
}
```

### Explanation

**1. Route Parameter**

```csharp
[HttpGet("{id}")]
```

The `{id}` represents a value received through the URL.

Example:

`/api/Student/2`

Here, the ID is 2.

**2. FirstOrDefault()**

```csharp
var student = students.FirstOrDefault(s => s.Id == id);
```

`FirstOrDefault()` searches the list and returns the first matching student.

- If a matching student is found, it returns that student.
- If no matching student is found, it returns null.

**3. If Condition**

```csharp
if (student == null)
{
    return NotFound("Student not found");
}
```

If the student does not exist, the API returns a 404 Not Found response.

**4. Return Student**

```csharp
return Ok(student);
```

If the student exists, the API returns the student information with status code 200.

### API URL

`GET https://localhost:<port>/api/Student/2`

### Expected Output

```json
{
  "id": 2,
  "name": "Lipsa",
  "subjects": [
    {
      "subjectId": 1,
      "subjectName": "Java",
      "marks": 98
    },
    {
      "subjectId": 2,
      "subjectName": "JavaScript",
      "marks": 98
    }
  ]
}
```

### If Student Does Not Exist

Request:

`GET https://localhost:<port>/api/Student/10`

Response:

```text
Student not found
```

Status code:

`404 Not Found`

## API 3: Get Subjects of a Student

```csharp
[HttpGet("{id}/subjects")]
public IActionResult GetStudentSubjects(int id)
{
    var student = students.FirstOrDefault(s => s.Id == id);

    if (student == null)
    {
        return NotFound("Student not found");
    }

    return Ok(student.Subjects);
}
```

### Explanation

**1. Route**

```csharp
[HttpGet("{id}/subjects")]
```

This endpoint accepts a student ID and returns the subjects of that student.

**2. Find Student**

```csharp
var student = students.FirstOrDefault(s => s.Id == id);
```

Searches for the student using the given ID.

**3. Check Student**

```csharp
if (student == null)
{
    return NotFound("Student not found");
}
```

If the student is not available, it returns a 404 response.

**4. Return Subjects**

```csharp
return Ok(student.Subjects);
```

Returns only the subject list of the selected student.

### API URL

`GET https://localhost:<port>/api/Student/1/subjects`

### Expected Output

```json
[
  {
    "subjectId": 1,
    "subjectName": "DBMS-I",
    "marks": 98
  },
  {
    "subjectId": 2,
    "subjectName": "DBMS-II",
    "marks": 98
  }
]
```

---

# 8. Understanding POST API Methods

## 8.1 What is HTTP POST?

POST is an HTTP method used to add new data to the server.

In this practical, POST is used to:

- Add a new student.
- Add a new subject to a student.

## API 4: Add a New Student

```csharp
[HttpPost]
public IActionResult AddStudent(Student student)
{
    var existingStudent = students.FirstOrDefault(s => s.Id == student.Id);

    if (existingStudent != null)
    {
        return BadRequest("Student with this ID already exists");
    }

    students.Add(student);

    return CreatedAtAction(
        nameof(GetStudentById),
        new { id = student.Id },
        student
    );
}
```

### Explanation

1. `[HttpPost]` tells ASP.NET Core that this method handles POST requests.
2. `Student student` receives the new student details from the request body.
3. `FirstOrDefault()` checks whether the same student ID already exists.
4. If the ID already exists, `BadRequest()` returns status code 400.
5. `students.Add(student)` adds the new student to the in-memory list.
6. `CreatedAtAction()` returns status code 201 Created along with the created student.

### API URL

`POST https://localhost:<port>/api/Student`

### Request Body (JSON)

```json
{
  "id": 6,
  "name": "Aarav",
  "subjects": [
    {
      "subjectId": 1,
      "subjectName": "C#",
      "marks": 90
    }
  ]
}
```

### Expected Result

A new student with ID 6 is added to the list.

Response status code:

`201 Created`

## API 5: Add a Subject to a Student

```csharp
[HttpPost("{id}/subjects")]
public IActionResult AddSubject(int id, Subject subject)
{
    var student = students.FirstOrDefault(s => s.Id == id);

    if (student == null)
    {
        return NotFound("Student not found");
    }

    var existingSubject = student.Subjects
        .FirstOrDefault(s => s.SubjectId == subject.SubjectId);

    if (existingSubject != null)
    {
        return BadRequest("Subject with this ID already exists for this student");
    }

    student.Subjects.Add(subject);

    return Ok(student);
}
```

### Explanation

1. The student ID is received from the URL.
2. The subject details are received from the request body.
3. The API first searches for the student.
4. If the student does not exist, it returns `404 Not Found`.
5. It checks whether the subject ID already exists for that student.
6. `student.Subjects.Add(subject)` adds the new subject to that student's subject list.
7. `Ok(student)` returns the updated student details.

### API URL

`POST https://localhost:<port>/api/Student/1/subjects`

### Request Body (JSON)

```json
{
  "subjectId": 3,
  "subjectName": "Python",
  "marks": 89
}
```

### Expected Result

Python is added to the subject list of student ID 1.

---

# 9. Understanding PUT API Methods

## 9.1 What is HTTP PUT?

PUT is an HTTP method used to update existing data.

In this practical, PUT is used to:

- Update student information.
- Update subject information.

## API 6: Update a Student

```csharp
[HttpPut("{id}")]
public IActionResult UpdateStudent(int id, Student updatedStudent)
{
    var student = students.FirstOrDefault(s => s.Id == id);

    if (student == null)
    {
        return NotFound("Student not found");
    }

    student.Name = updatedStudent.Name;

    return Ok(student);
}
```

### Explanation

1. `[HttpPut("{id}")]` accepts the student ID from the URL.
2. `Student updatedStudent` receives the updated student data from the request body.
3. `FirstOrDefault()` searches for the student whose ID matches the URL ID.
4. If the student is not found, the API returns `404 Not Found`.
5. `student.Name = updatedStudent.Name` changes the student's name.
6. `Ok(student)` returns the updated student with status code 200.

### API URL

`PUT https://localhost:<port>/api/Student/2`

### Request Body (JSON)

```json
{
  "id": 2,
  "name": "Lipsa Patel",
  "subjects": []
}
```

### Expected Result

The name of student ID 2 is updated to `Lipsa Patel`.

**Note:** This example updates only the student's name. It does not replace the student's subject list.

## API 7: Update a Subject

```csharp
[HttpPut("{id}/subjects/{subjectId}")]
public IActionResult UpdateSubject(int id, int subjectId, Subject updatedSubject)
{
    var student = students.FirstOrDefault(s => s.Id == id);

    if (student == null)
    {
        return NotFound("Student not found");
    }

    var subject = student.Subjects
        .FirstOrDefault(s => s.SubjectId == subjectId);

    if (subject == null)
    {
        return NotFound("Subject not found");
    }

    subject.SubjectName = updatedSubject.SubjectName;
    subject.Marks = updatedSubject.Marks;

    return Ok(subject);
}
```

### Explanation

1. The URL contains both the student ID and subject ID.
2. The API first finds the student.
3. It then searches for the subject inside that student's subject list.
4. If either record is missing, the API returns `404 Not Found`.
5. The subject name and marks are updated.
6. `Ok(subject)` returns the updated subject.

### API URL

`PUT https://localhost:<port>/api/Student/1/subjects/3`

### Request Body (JSON)

```json
{
  "subjectId": 3,
  "subjectName": "Python Programming",
  "marks": 94
}
```

### Expected Result

The subject name and marks of subject ID 3 belonging to student ID 1 are updated.

---

# 10. Understanding DELETE API Methods

## 10.1 What is HTTP DELETE?

DELETE is an HTTP method used to remove existing data from the server.

In this practical, DELETE is used to:

- Delete a student.
- Delete a subject from a student.

## API 8: Delete a Student

```csharp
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
```

### Explanation

1. `[HttpDelete("{id}")]` accepts the student ID from the URL.
2. `FirstOrDefault()` searches for the student.
3. If the student does not exist, `NotFound()` returns status code 404.
4. `students.Remove(student)` removes the student from the list.
5. `Ok()` returns a success message with status code 200.

### API URL

`DELETE https://localhost:<port>/api/Student/2`

### Expected Result

Student ID 2 and the subjects stored inside that student object are removed from the list.

## API 9: Delete a Subject

```csharp
[HttpDelete("{id}/subjects/{subjectId}")]
public IActionResult DeleteSubject(int id, int subjectId)
{
    var student = students.FirstOrDefault(s => s.Id == id);

    if (student == null)
    {
        return NotFound("Student not found");
    }

    var subject = student.Subjects
        .FirstOrDefault(s => s.SubjectId == subjectId);

    if (subject == null)
    {
        return NotFound("Subject not found");
    }

    student.Subjects.Remove(subject);

    return Ok("Subject deleted successfully");
}
```

### Explanation

1. The API receives the student ID and subject ID from the URL.
2. It searches for the student.
3. It searches for the subject inside the student's subject list.
4. If the student or subject is not found, it returns `404 Not Found`.
5. `student.Subjects.Remove(subject)` removes only that subject.
6. `Ok()` returns a success message.

### API URL

`DELETE https://localhost:<port>/api/Student/1/subjects/3`

### Expected Result

Only subject ID 3 is removed from student ID 1. The student and the other subjects remain in the list.

---

### HTTP Status Codes

| Status Code | Meaning | When it is used |
|---|---|---|
| 200 | OK | Data fetched, updated, or deleted successfully |
| 201 | Created | New student created successfully |
| 400 | Bad Request | Duplicate student or subject ID |
| 404 | Not Found | Student or subject does not exist |

---

# 13. Important Points to Remember

1. A Controller handles incoming API requests.
2. An Action Method handles a particular request.
3. `Student` and `Subject` are model classes.
4. `List<Student>` stores multiple student objects.
5. `List<Subject>` stores multiple subjects for one student.
6. `static` makes the list a class-level member.
7. `[HttpGet]` is used to retrieve data.
8. `[HttpPost]` is used to add new data.
9. `[HttpPut]` is used to update existing data.
10. `[HttpDelete]` is used to remove data.
11. `[Route("api/[controller]")]` defines the controller's base route.
12. `FirstOrDefault()` searches for the first matching record.
13. `Add()` inserts an object into a list.
14. `Remove()` removes an object from a list.
15. `Ok()` returns HTTP status code 200.
16. `CreatedAtAction()` returns HTTP status code 201.
17. `BadRequest()` returns HTTP status code 400.
18. `NotFound()` returns HTTP status code 404.
19. `MapControllers()` maps controller endpoints.
20. In-memory data is temporary and is not stored permanently in a database.
