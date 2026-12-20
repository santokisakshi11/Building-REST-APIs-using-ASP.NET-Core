# Lab 02 – C# Classes, Objects, Lists and Dictionary

## A1. Create a Faculty Class

**Aim:** Write a program to create a class named `Faculty` with ID, Name, Age, Weight and Height as data members. Create two member functions: `GetFacultyDetails()` and `DisplayFacultyDetails()`.

### Faculty.cs

```csharp
namespace Lab3
{
    internal class Faculty
    {
        public int ID;
        public string Name;
        public int Age;
        public double Weight;
        public double Height;

        public void GetFacultyDetails()
        {
            Console.Write("Enter Faculty ID: ");
            ID = Convert.ToInt32(Console.ReadLine());

            Console.Write("Enter Name: ");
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
            Console.WriteLine("\nFaculty ID: " + ID);
            Console.WriteLine("Name: " + Name);
            Console.WriteLine("Age: " + Age);
            Console.WriteLine("Weight: " + Weight);
            Console.WriteLine("Height: " + Height);
        }
    }
}
```

### Program.cs

```csharp
namespace Lab3
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Faculty f1 = new Faculty();

            f1.GetFacultyDetails();
            f1.DisplayFacultyDetails();
        }
    }
}
```

### Explanation

- `Faculty` is a class containing five data members.
- `f1` is an object of the Faculty class.
- `GetFacultyDetails()` accepts input from the user.
- `DisplayFacultyDetails()` displays the entered details.

---

## A2. Create an Employee Class for Five Employees

**Aim:** Create an `Employee` class with Emp_ID, Name, Department, Designation and Salary. Accept and display details for five employees.

### Employee.cs

```csharp
namespace Lab3
{
    internal class Employee
    {
        public int Emp_ID;
        public string Name;
        public string Department;
        public string Designation;
        public double Salary;

        public void GetEmpDetails()
        {
            Console.Write("Enter Employee ID: ");
            Emp_ID = Convert.ToInt32(Console.ReadLine());

            Console.Write("Enter Name: ");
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
            Console.WriteLine("\nEmployee ID: " + Emp_ID);
            Console.WriteLine("Name: " + Name);
            Console.WriteLine("Department: " + Department);
            Console.WriteLine("Designation: " + Designation);
            Console.WriteLine("Salary: " + Salary);
        }
    }
}
```

### Program.cs

```csharp
namespace Lab3
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Employee[] employees = new Employee[5];

            for (int i = 0; i < 5; i++)
            {
                employees[i] = new Employee();

                Console.WriteLine("\nEnter Details of Employee " + (i + 1));
                employees[i].GetEmpDetails();
            }

            Console.WriteLine("\n----- Employee Details -----");

            for (int i = 0; i < 5; i++)
            {
                employees[i].DisplayEmpDetails();
            }
        }
    }
}
```

### Explanation

- `Employee[] employees` creates an array to store five employee objects.
- The first `for` loop accepts employee details.
- The second `for` loop displays all employee details.
- Each array position stores one Employee object.

---

## A3. Create a Car Class Using Constructor

**Aim:** Create a class named `Car` with Make, Model, Year, FuelType and Horsepower as data members. Initialize these members using a constructor and display the details.

### Car.cs

```csharp
namespace Lab3
{
    internal class Car
    {
        public string Make;
        public string Model;
        public int Year;
        public string FuelType;
        public int Horsepower;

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
            Console.WriteLine("Make: " + Make);
            Console.WriteLine("Model: " + Model);
            Console.WriteLine("Year: " + Year);
            Console.WriteLine("Fuel Type: " + FuelType);
            Console.WriteLine("Horsepower: " + Horsepower);
        }
    }
}
```

### Program.cs

```csharp
namespace Lab3
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Car c1 = new Car("Porsche", "911", 2025, "Petrol", 640);

            c1.DisplayCarDetails();
        }
    }
}
```

### Explanation

- A constructor initializes the object's data members.
- The constructor name must be the same as the class name.
- When we create `new Car(...)`, the constructor is called automatically.
- Values are passed through the constructor.

---

## A4. Shopping Cart Using List

**Aim:** Create a shopping cart using `List<CartItem>` that supports adding items, removing items, viewing the cart and calculating the total bill with a discount.

### CartItem.cs

```csharp
namespace Lab3
{
    internal class CartItem
    {
        public int ID;
        public string Name;
        public double Price;
        public int Quantity;

        public double GetAmount()
        {
            return Price * Quantity;
        }

        public void Display()
        {
            Console.WriteLine(ID + "\t" + Name + "\t" + Price + "\t" + Quantity + "\t" + GetAmount());
        }
    }
}
```

### Program.cs

```csharp
namespace Lab3
{
    internal class Program
    {
        static List<CartItem> cart = new List<CartItem>();

        static void Main(string[] args)
        {
            while (true)
            {
                Console.WriteLine("\n1. Add Item");
                Console.WriteLine("2. Remove Item");
                Console.WriteLine("3. View Cart");
                Console.WriteLine("4. Calculate Total");
                Console.WriteLine("5. Exit");

                Console.Write("Enter Choice: ");
                int choice = Convert.ToInt32(Console.ReadLine());

                switch (choice)
                {
                    case 1:
                        AddItem();
                        break;

                    case 2:
                        RemoveItem();
                        break;

                    case 3:
                        ViewCart();
                        break;

                    case 4:
                        CalculateTotal();
                        break;

                    case 5:
                        return;

                    default:
                        Console.WriteLine("Invalid Choice");
                        break;
                }
            }
        }

        static void AddItem()
        {
            CartItem item = new CartItem();

            Console.Write("Enter Item ID: ");
            item.ID = Convert.ToInt32(Console.ReadLine());

            Console.Write("Enter Item Name: ");
            item.Name = Console.ReadLine();

            Console.Write("Enter Price: ");
            item.Price = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter Quantity: ");
            item.Quantity = Convert.ToInt32(Console.ReadLine());

            cart.Add(item);

            Console.WriteLine("Item Added Successfully");
        }

        static void RemoveItem()
        {
            Console.Write("Enter Item ID to Remove: ");
            int id = Convert.ToInt32(Console.ReadLine());

            CartItem item = cart.Find(x => x.ID == id);

            if (item != null)
            {
                cart.Remove(item);
                Console.WriteLine("Item Removed Successfully");
            }
            else
            {
                Console.WriteLine("Item Not Found");
            }
        }

        static void ViewCart()
        {
            Console.WriteLine("\nID\tName\tPrice\tQuantity\tAmount");

            foreach (CartItem item in cart)
            {
                item.Display();
            }
        }

        static void CalculateTotal()
        {
            double total = 0;

            foreach (CartItem item in cart)
            {
                total = total + item.GetAmount();
            }

            Console.WriteLine("Total Amount: " + total);

            if (total >= 5000)
            {
                double discount = total * 0.10;
                total = total - discount;

                Console.WriteLine("Discount: " + discount);
            }

            Console.WriteLine("Final Amount: " + total);
        }
    }
}
```

### Explanation

- `List<CartItem>` stores multiple cart item objects.
- `cart.Add(item)` adds an item to the list.
- `cart.Find(x => x.ID == id)` searches for an item using its ID.
- `cart.Remove(item)` removes the selected item.
- `foreach` displays all cart items.
- A 10% discount is applied when the total amount is ₹5000 or more.

---

## A5. Product Catalog Using Dictionary

**Aim:** Create a product catalog using `Dictionary<string, Product>` that supports adding products, updating stock, searching products and generating bills.

### Product.cs

```csharp
namespace Lab3
{
    internal class Product
    {
        public string Name;
        public double Price;
        public int Stock;

        public void Display()
        {
            Console.WriteLine("Name: " + Name);
            Console.WriteLine("Price: " + Price);
            Console.WriteLine("Stock: " + Stock);
        }
    }
}
```

### Program.cs

```csharp
namespace Lab3
{
    internal class Program
    {
        static Dictionary<string, Product> products = new Dictionary<string, Product>();

        static void Main(string[] args)
        {
            while (true)
            {
                Console.WriteLine("\n1. Add Product");
                Console.WriteLine("2. Update Stock");
                Console.WriteLine("3. Search Product");
                Console.WriteLine("4. Generate Bill");
                Console.WriteLine("5. Display Products");
                Console.WriteLine("6. Exit");

                Console.Write("Enter Choice: ");
                int choice = Convert.ToInt32(Console.ReadLine());

                switch (choice)
                {
                    case 1:
                        AddProduct();
                        break;

                    case 2:
                        UpdateStock();
                        break;

                    case 3:
                        SearchProduct();
                        break;

                    case 4:
                        GenerateBill();
                        break;

                    case 5:
                        DisplayProducts();
                        break;

                    case 6:
                        return;

                    default:
                        Console.WriteLine("Invalid Choice");
                        break;
                }
            }
        }

        static void AddProduct()
        {
            Console.Write("Enter Product ID: ");
            string id = Console.ReadLine();

            if (products.ContainsKey(id))
            {
                Console.WriteLine("Product Already Exists");
                return;
            }

            Product p = new Product();

            Console.Write("Enter Product Name: ");
            p.Name = Console.ReadLine();

            Console.Write("Enter Price: ");
            p.Price = Convert.ToDouble(Console.ReadLine());

            Console.Write("Enter Stock: ");
            p.Stock = Convert.ToInt32(Console.ReadLine());

            products.Add(id, p);

            Console.WriteLine("Product Added Successfully");
        }

        static void UpdateStock()
        {
            Console.Write("Enter Product ID: ");
            string id = Console.ReadLine();

            if (products.ContainsKey(id))
            {
                Console.Write("Enter New Stock: ");
                products[id].Stock = Convert.ToInt32(Console.ReadLine());

                Console.WriteLine("Stock Updated Successfully");
            }
            else
            {
                Console.WriteLine("Product Not Found");
            }
        }

        static void SearchProduct()
        {
            Console.Write("Enter Product ID: ");
            string id = Console.ReadLine();

            if (products.ContainsKey(id))
            {
                products[id].Display();
            }
            else
            {
                Console.WriteLine("Product Not Found");
            }
        }

        static void GenerateBill()
        {
            Console.Write("Enter Product ID: ");
            string id = Console.ReadLine();

            if (products.ContainsKey(id))
            {
                Console.Write("Enter Quantity: ");
                int quantity = Convert.ToInt32(Console.ReadLine());

                Product p = products[id];

                if (quantity <= p.Stock && quantity > 0)
                {
                    double total = p.Price * quantity;

                    p.Stock = p.Stock - quantity;

                    Console.WriteLine("\n----- Bill -----");
                    Console.WriteLine("Product Name: " + p.Name);
                    Console.WriteLine("Price: " + p.Price);
                    Console.WriteLine("Quantity: " + quantity);
                    Console.WriteLine("Total Amount: " + total);
                }
                else
                {
                    Console.WriteLine("Insufficient Stock");
                }
            }
            else
            {
                Console.WriteLine("Product Not Found");
            }
        }

        static void DisplayProducts()
        {
            foreach (var item in products)
            {
                Console.WriteLine("\nProduct ID: " + item.Key);
                item.Value.Display();
            }
        }
    }
}
```

### Explanation

- `Dictionary<string, Product>` stores products using Product ID as the key.
- `ContainsKey(id)` checks whether a product exists.
- `products.Add(id, p)` adds a new product.
- `products[id]` accesses a product using its ID.
- `products[id].Stock` updates the product stock.
- `foreach` displays all products.
- When a bill is generated, the purchased quantity is deducted from available stock.

---

**Important:** Each question is a separate console program. Keep its model class and `Program.cs` together in its own project, because each program has its own `Main()` method.
