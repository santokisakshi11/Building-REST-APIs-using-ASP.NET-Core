# C# Class, Object, Constructor, List and Dictionary Programs

These five programs are written in **beginner-friendly C#**. Each
program is independent, so create a separate Console App for each
question or replace the contents of `Program.cs` before running the next
program.

------------------------------------------------------------------------

## 1. Faculty Class

**Question:** Create a class named `Faculty` with ID, Name, Age, Weight
and Height as data members. Create `GetFacultyDetails()` to accept
details and `DisplayFacultyDetails()` to display them.

### Solution

``` csharp
using System;

class Faculty
{
    int ID;
    string Name;
    int Age;
    double Weight;
    double Height;

    public void GetFacultyDetails()
    {
        Console.Write("Enter Faculty ID: ");
        ID = Convert.ToInt32(Console.ReadLine());

        Console.Write("Enter Faculty Name: ");
        Name = Console.ReadLine();

        Console.Write("Enter Age: ");
        Age = Convert.ToInt32(Console.ReadLine());

        Console.Write("Enter Weight: ");
        Weight = Convert.ToDouble(Console.ReadLine());

        Console.Write("Enter Height: ");
        Height = Convert.ToDouble(Console.ReadLine());
    }

    public void DisplayFacultyDetails()
    {
        Console.WriteLine("\n--- Faculty Details ---");
        Console.WriteLine("ID: " + ID);
        Console.WriteLine("Name: " + Name);
        Console.WriteLine("Age: " + Age);
        Console.WriteLine("Weight: " + Weight);
        Console.WriteLine("Height: " + Height);
    }
}

class Program
{
    static void Main()
    {
        Faculty faculty = new Faculty();

        faculty.GetFacultyDetails();
        faculty.DisplayFacultyDetails();
    }
}
```

### Explanation

-   `Faculty` is a class containing five data members.
-   `GetFacultyDetails()` takes input from the user.
-   `DisplayFacultyDetails()` displays the entered information.
-   `new Faculty()` creates one Faculty object.

------------------------------------------------------------------------

## 2. Employee Details for Five Employees

**Question:** Create an `Employee` class with Emp_ID, Name, Department,
Designation and Salary. Use `GetEmpDetails()` and `DisplayEmpDetails()`
for five different employee objects.

### Solution

``` csharp
using System;

class Employee
{
    int Emp_ID;
    string Name;
    string Department;
    string Designation;
    double Salary;

    public void GetEmpDetails()
    {
        Console.Write("Enter Employee ID: ");
        Emp_ID = Convert.ToInt32(Console.ReadLine());

        Console.Write("Enter Employee Name: ");
        Name = Console.ReadLine();

        Console.Write("Enter Department: ");
        Department = Console.ReadLine();

        Console.Write("Enter Designation: ");
        Designation = Console.ReadLine();

        Console.Write("Enter Salary: ");
        Salary = Convert.ToDouble(Console.ReadLine());
    }

    public void DisplayEmpDetails()
    {
        Console.WriteLine("\n--- Employee Details ---");
        Console.WriteLine("Employee ID: " + Emp_ID);
        Console.WriteLine("Name: " + Name);
        Console.WriteLine("Department: " + Department);
        Console.WriteLine("Designation: " + Designation);
        Console.WriteLine("Salary: " + Salary);
    }
}

class Program
{
    static void Main()
    {
        Employee[] employees = new Employee[5];

        for (int i = 0; i < 5; i++)
        {
            Console.WriteLine("\nEnter details of Employee " + (i + 1));

            employees[i] = new Employee();
            employees[i].GetEmpDetails();
        }

        Console.WriteLine("\n========== All Employee Details ==========");

        for (int i = 0; i < 5; i++)
        {
            employees[i].DisplayEmpDetails();
        }
    }
}
```

### Explanation

-   `Employee[] employees = new Employee[5]` creates an array that can
    store five Employee object references.
-   The first loop creates each object using `new Employee()` and
    accepts its details.
-   The second loop displays the details of all five employees.
-   Each object stores its own employee information.

------------------------------------------------------------------------

## 3. Car Details Using a Constructor

**Question:** Create a `Car` object with Make, Model, Year, FuelType and
Horsepower details using a constructor.

### Solution

``` csharp
using System;

class Car
{
    string Make;
    string Model;
    int Year;
    string FuelType;
    int Horsepower;

    public Car(string make, string model, int year, string fuelType, int horsepower)
    {
        Make = make;
        Model = model;
        Year = year;
        FuelType = fuelType;
        Horsepower = horsepower;
    }

    public void DisplayCarDetails()
    {
        Console.WriteLine("\n--- Premium Sports Car Details ---");
        Console.WriteLine("Make: " + Make);
        Console.WriteLine("Model: " + Model);
        Console.WriteLine("Year: " + Year);
        Console.WriteLine("Fuel Type: " + FuelType);
        Console.WriteLine("Horsepower: " + Horsepower);
    }
}

class Program
{
    static void Main()
    {
        Car car = new Car("Porsche", "911", 2025, "Petrol", 640);

        car.DisplayCarDetails();
    }
}
```

### Explanation

-   A constructor has the same name as its class: `Car`.
-   A constructor does not have a return type.
-   The constructor is called automatically when `new Car(...)` creates
    the object.
-   The values passed while creating the object are assigned to the data
    members.
-   Here, the car details are supplied directly in `Main()`. You can
    change these values as required.

------------------------------------------------------------------------

## 4. Shopping Cart Using `List<CartItem>`

**Question:** Implement a Shopping Cart using `List<CartItem>` with
features to add items, remove items, view cart details and calculate the
total amount with discount.

### Solution

``` csharp
using System;
using System.Collections.Generic;

class CartItem
{
    public string Name;
    public double Price;
    public int Quantity;

    public CartItem(string name, double price, int quantity)
    {
        Name = name;
        Price = price;
        Quantity = quantity;
    }
}

class Program
{
    static void Main()
    {
        List<CartItem> cart = new List<CartItem>();
        int choice;

        do
        {
            Console.WriteLine("\n===== Shopping Cart =====");
            Console.WriteLine("1. Add Item");
            Console.WriteLine("2. Remove Item");
            Console.WriteLine("3. View Cart");
            Console.WriteLine("4. Calculate Total with Discount");
            Console.WriteLine("5. Exit");
            Console.Write("Enter your choice: ");
            choice = Convert.ToInt32(Console.ReadLine());

            switch (choice)
            {
                case 1:
                    Console.Write("Enter item name: ");
                    string name = Console.ReadLine();

                    Console.Write("Enter price: ");
                    double price = Convert.ToDouble(Console.ReadLine());

                    Console.Write("Enter quantity: ");
                    int quantity = Convert.ToInt32(Console.ReadLine());

                    cart.Add(new CartItem(name, price, quantity));
                    Console.WriteLine("Item added successfully.");
                    break;

                case 2:
                    Console.Write("Enter item name to remove: ");
                    string removeName = Console.ReadLine();

                    bool removed = false;

                    for (int i = 0; i < cart.Count; i++)
                    {
                        if (cart[i].Name.Equals(removeName, StringComparison.OrdinalIgnoreCase))
                        {
                            cart.RemoveAt(i);
                            removed = true;
                            break;
                        }
                    }

                    if (removed)
                        Console.WriteLine("Item removed successfully.");
                    else
                        Console.WriteLine("Item not found.");
                    break;

                case 3:
                    Console.WriteLine("\n--- Cart Items ---");

                    if (cart.Count == 0)
                    {
                        Console.WriteLine("Cart is empty.");
                    }
                    else
                    {
                        foreach (CartItem item in cart)
                        {
                            Console.WriteLine(
                                item.Name + " | Price: " + item.Price +
                                " | Quantity: " + item.Quantity +
                                " | Amount: " + (item.Price * item.Quantity));
                        }
                    }
                    break;

                case 4:
                    double total = 0;

                    foreach (CartItem item in cart)
                    {
                        total = total + (item.Price * item.Quantity);
                    }

                    double discount = 0;

                    // Apply 10% discount when the total is Rs. 1000 or more.
                    if (total >= 1000)
                    {
                        discount = total * 0.10;
                    }

                    double finalAmount = total - discount;

                    Console.WriteLine("Total Amount: Rs. " + total);
                    Console.WriteLine("Discount: Rs. " + discount);
                    Console.WriteLine("Final Amount: Rs. " + finalAmount);
                    break;

                case 5:
                    Console.WriteLine("Thank you for shopping!");
                    break;

                default:
                    Console.WriteLine("Invalid choice.");
                    break;
            }

        } while (choice != 5);
    }
}
```

### Explanation

-   `CartItem` represents one item in the cart.
-   `List<CartItem>` stores multiple CartItem objects.
-   `cart.Add()` adds a new item to the list.
-   `cart.RemoveAt(i)` removes an item at a particular index.
-   `cart.Count` gives the number of items in the list.
-   The total is calculated as `Price * Quantity` for every item.
-   **Discount rule used in this example:** if the total is Rs. 1000 or
    more, the customer receives a 10% discount. This is an example rule
    and can be changed.

### Why use `List<CartItem>`?

A cart can contain a different number of items. A List can grow when
items are added and shrink when items are removed. Each list element is
a `CartItem` object containing the item's name, price and quantity.

------------------------------------------------------------------------

## 5. Product Catalog and Inventory Management Using `Dictionary<string, Product>`

**Question:** Develop a Product Catalog and Inventory Management System
using `Dictionary<string, Product>` with features for adding products,
updating stock, searching and generating bills.

### Solution

``` csharp
using System;
using System.Collections.Generic;

class Product
{
    public string Name;
    public double Price;
    public int Stock;

    public Product(string name, double price, int stock)
    {
        Name = name;
        Price = price;
        Stock = stock;
    }
}

class Program
{
    static void Main()
    {
        Dictionary<string, Product> products =
            new Dictionary<string, Product>();

        int choice;

        do
        {
            Console.WriteLine("\n===== Product Catalog and Inventory =====");
            Console.WriteLine("1. Add Product");
            Console.WriteLine("2. Update Stock");
            Console.WriteLine("3. Search Product");
            Console.WriteLine("4. Generate Bill");
            Console.WriteLine("5. Display All Products");
            Console.WriteLine("6. Exit");
            Console.Write("Enter your choice: ");
            choice = Convert.ToInt32(Console.ReadLine());

            switch (choice)
            {
                case 1:
                    Console.Write("Enter Product ID: ");
                    string id = Console.ReadLine();

                    if (products.ContainsKey(id))
                    {
                        Console.WriteLine("Product ID already exists.");
                        break;
                    }

                    Console.Write("Enter Product Name: ");
                    string name = Console.ReadLine();

                    Console.Write("Enter Price: ");
                    double price = Convert.ToDouble(Console.ReadLine());

                    Console.Write("Enter Stock Quantity: ");
                    int stock = Convert.ToInt32(Console.ReadLine());

                    products.Add(id, new Product(name, price, stock));
                    Console.WriteLine("Product added successfully.");
                    break;

                case 2:
                    Console.Write("Enter Product ID: ");
                    string updateId = Console.ReadLine();

                    if (products.ContainsKey(updateId))
                    {
                        Console.Write("Enter quantity to add to stock: ");
                        int newStock = Convert.ToInt32(Console.ReadLine());

                        products[updateId].Stock =
                            products[updateId].Stock + newStock;

                        Console.WriteLine("Stock updated successfully.");
                    }
                    else
                    {
                        Console.WriteLine("Product not found.");
                    }
                    break;

                case 3:
                    Console.Write("Enter Product ID to search: ");
                    string searchId = Console.ReadLine();

                    if (products.ContainsKey(searchId))
                    {
                        Product p = products[searchId];

                        Console.WriteLine("\nProduct Found");
                        Console.WriteLine("Name: " + p.Name);
                        Console.WriteLine("Price: " + p.Price);
                        Console.WriteLine("Available Stock: " + p.Stock);
                    }
                    else
                    {
                        Console.WriteLine("Product not found.");
                    }
                    break;

                case 4:
                    Console.Write("Enter Product ID: ");
                    string billId = Console.ReadLine();

                    if (products.ContainsKey(billId))
                    {
                        Product p = products[billId];

                        Console.Write("Enter purchase quantity: ");
                        int purchaseQuantity =
                            Convert.ToInt32(Console.ReadLine());

                        if (purchaseQuantity > 0 && purchaseQuantity <= p.Stock)
                        {
                            double total = p.Price * purchaseQuantity;

                            p.Stock = p.Stock - purchaseQuantity;

                            Console.WriteLine("\n========== BILL ==========");
                            Console.WriteLine("Product: " + p.Name);
                            Console.WriteLine("Price: Rs. " + p.Price);
                            Console.WriteLine("Quantity: " + purchaseQuantity);
                            Console.WriteLine("Total Amount: Rs. " + total);
                            Console.WriteLine("==========================");
                            Console.WriteLine("Bill generated successfully.");
                        }
                        else
                        {
                            Console.WriteLine("Invalid quantity or insufficient stock.");
                        }
                    }
                    else
                    {
                        Console.WriteLine("Product not found.");
                    }
                    break;

                case 5:
                    Console.WriteLine("\n--- All Products ---");

                    if (products.Count == 0)
                    {
                        Console.WriteLine("No products available.");
                    }
                    else
                    {
                        foreach (KeyValuePair<string, Product> item in products)
                        {
                            Console.WriteLine(
                                "ID: " + item.Key +
                                " | Name: " + item.Value.Name +
                                " | Price: " + item.Value.Price +
                                " | Stock: " + item.Value.Stock);
                        }
                    }
                    break;

                case 6:
                    Console.WriteLine("Exiting Inventory System.");
                    break;

                default:
                    Console.WriteLine("Invalid choice.");
                    break;
            }

        } while (choice != 6);
    }
}
```

### Explanation

-   `Product` is a class that stores product name, price and stock.
-   `Dictionary<string, Product>` stores products as key-value pairs.
-   The **key** is the Product ID (`string`).
-   The **value** is the Product object.
-   `products.Add(id, new Product(...))` adds a product.
-   `products.ContainsKey(id)` checks whether a Product ID exists.
-   `products[id]` accesses the Product object for that ID.
-   During billing, the program checks stock, calculates the bill and
    decreases the available stock.

### Example of Dictionary

Suppose these products are added:

  Key (Product ID)   Value (Product)
  ------------------ -------------------------------
  P101               Laptop, Rs. 50000, Stock: 5
  P102               Mouse, Rs. 500, Stock: 20
  P103               Keyboard, Rs. 1000, Stock: 10

The Product ID is used to find the corresponding Product object quickly.

------------------------------------------------------------------------

## Important Concepts to Remember

  -----------------------------------------------------------------------
  Concept                 Meaning                 Used in
  ----------------------- ----------------------- -----------------------
  Class                   A blueprint for         Programs 1--5
                          creating objects        

  Object                  An instance of a class  Programs 1--5

  Method                  A function declared     Programs 1--2
                          inside a class          

  Constructor             A special member called Program 3
                          when an object is       
                          created                 

  Array                   Stores a fixed number   Program 2
                          of elements             

  List                    Stores a collection     Program 4
                          that can grow or shrink 

  Dictionary              Stores data as          Program 5
                          key-value pairs         
  -----------------------------------------------------------------------

## Practice Questions

1.  Add an email field to the Faculty class and display it.
2.  Display the employee who receives the highest salary.
3.  Take car details from the user and pass them to the constructor.
4.  Modify the shopping cart so that it can increase the quantity of an
    existing item.
5.  Add a feature to the product catalog to display products whose stock
    is below 5.

**Note:** These are simple console-based examples for learning classes,
objects, constructors, List and Dictionary. Input validation and
database storage are not included.
