# Employee Management System
### Python | Object-Oriented Programming (OOP)

---

# 1. Project Overview

## What is this project?

Employee Management System is a menu-driven, console-based application developed using Python.

This project is designed to manage basic information about persons, employees, managers, and developers.

A user can create records, view employee details, search employees, update information, and delete employee records.

## What problem does this project solve?

When a company has multiple employees, it needs to maintain their information.

For example:

- Employee Name
- Employee Age
- Employee ID
- Employee Salary
- Manager Department
- Developer Programming Language

This project provides a simple way to manage these records through a menu-based system.

## What can this project do?

| Option | Operation | Work |
|---|---|---|
| 1 | Create a Person | Creates a person with name and age. |
| 2 | Create an Employee | Creates an employee with ID and salary. |
| 3 | Create a Manager | Creates a manager with department details. |
| 4 | Create a Developer | Creates a developer with programming language. |
| 5 | Show All Details | Displays all employee records. |
| 6 | Search Employee | Searches an employee using Employee ID. |
| 7 | Update Employee | Updates name, age, or salary. |
| 8 | Delete Employee | Deletes an employee record. |
| 9 | Check Inheritance | Checks inheritance relationships. |
| 10 | Exit | Closes the application. |

---

# 2. Technology Used

## 2.1 Python 3

**What is Python?**

Python is a high-level, general-purpose programming language. It has simple syntax that makes it easier to write and understand code.

**What does it do?**

Python is used to develop software, applications, automation programs, websites, and many other types of programs.

**Why is Python used in this project?**

Python is used to write the complete Employee Management System, including classes, objects, functions, data handling, and application logic.

**Example from the project:**

```python
class Person:
    def __init__(self, name="", age=0):
        self.name = name
        self.age = age
```

This code creates a Python class and initializes its data.

## 2.2 Object-Oriented Programming (OOP)

**What is OOP?**

OOP stands for Object-Oriented Programming.

It is a programming approach in which code is organized using classes and objects.

**What does it do?**

It organizes data and functions together, supports code reuse, and makes programs easier to manage.

**Why is OOP used in this project?**

This project has different types of people, such as employees, managers, and developers.

OOP allows us to create separate classes for each type while reusing common properties and methods.

## 2.3 Command Line Interface (CLI)

**What is CLI?**

CLI stands for Command Line Interface. It is a text-based interface that allows users to interact with a program through a terminal.

**What does it do?**

It accepts user input and displays program output using text.

**Why is CLI used in this project?**

It allows users to operate the Employee Management System using a simple numbered menu without requiring a graphical interface.

**Example:**

```python
choice = input("Enter your choice: ")
```

The user enters a number to select an operation.

## 2.4 Python Data Structures

The project uses two built-in Python data structures:

- List – To store Person objects.
- Dictionary – To store Employee objects.

These are explained in Section 7.

## Technology Summary

| Technology | Purpose in Project |
|---|---|
| Python 3 | Main programming language |
| OOP | Organizing code into classes and objects |
| CLI | Interacting with the user |
| List | Storing person records |
| Dictionary | Storing employee records |
| Exception Handling | Handling errors and invalid inputs |

**Note:** This project does not use any external framework, database, HTML, CSS, or JavaScript.

---

# 3. Classes and Objects

Classes and objects are the foundation of this project.

## 3.1 Class

**What is a Class?**

A class is a blueprint or template used to create objects.

Think of a class as a design of a house. The design describes how a house should be built, but the actual house is created using that design.

Similarly, a class defines the properties and methods that its objects can have.

**What does it do?**

- Groups related data and functions.
- Defines object properties.
- Defines object behavior.
- Helps organize code.

**Why is it used in this project?**

Different types of records need different information. Classes help organize these records.

**Code from the project:**

```python
class Person:
    pass

class Employee(Person):
    pass

class Manager(Employee):
    pass

class Developer(Employee):
    pass

class EmployeeManagementSystem:
    pass
```

**Classes used in this project:**

1. Person
2. Employee
3. Manager
4. Developer
5. EmployeeManagementSystem

Each class has a different responsibility.

## 3.2 Object

**What is an Object?**

An object is an instance of a class.

In simple words, a class is a design, and an object is something created using that design.

**What does it do?**

An object stores its own information and can use the methods defined in its class.

**Why is it used in this project?**

Objects allow us to create different people and employees using the same class structure.

**Code from the project:**

```python
person = Person(name, age)

employee = Employee(name, age, employee_id, salary)
```

**Explanation:**

- `Person` is the class.
- `person` is the object.
- `Employee` is the class.
- `employee` is the object.

For example:

```python
person1 = Person("Rahul", 25)
person2 = Person("Amit", 30)
```

Both objects belong to the same class, but they contain different information.

---

# 4. Constructor and Destructor

## 4.1 Constructor (`__init__`)

**What is a Constructor?**

A constructor is a special method used to initialize an object when it is created.

In Python, `__init__()` is automatically called after a new object is created.

**What does it do?**

It assigns initial values to an object's attributes.

**Why is it used in this project?**

When a new Person, Employee, Manager, or Developer object is created, the constructor stores the information provided by the user.

**Code from the project:**

```python
class Person:

    def __init__(self, name="", age=0):
        self.name = name
        self.age = age
```

**Explanation of each part:**

| Code | Meaning |
|---|---|
| `def` | Keyword used to define a function. |
| `__init__()` | Special initialization method. |
| `self` | Refers to the current object. |
| `name=""` | Default name is an empty string. |
| `age=0` | Default age is zero. |
| `self.name` | Stores the name in the object. |
| `self.age` | Stores the age in the object. |

**What is `self`?**

`self` refers to the current object.

It allows us to access and store information belonging to that object.

Example:

```python
person1 = Person("Rahul", 25)
person2 = Person("Amit", 30)
```

- `person1.name` contains Rahul.
- `person2.name` contains Amit.

Each object maintains its own information.

## 4.2 Destructor (`__del__`)

**What is a Destructor?**

A destructor is a special method that can be called when an object is being finalized.

**What does it do?**

It can perform cleanup operations when an object is no longer needed.

**Why is it used in this project?**

The destructor is included to demonstrate the Python destructor concept.

**Code from the project:**

```python
def __del__(self):
    # No external resources need cleanup.
    pass
```

**Explanation:**

- `__del__()` is the destructor method.
- `self` refers to the current object.
- `pass` means no operation is performed.

There are no external resources to clean up in this project.

**Note:** Python does not guarantee exactly when `__del__()` will execute.

---

# 5. Inheritance

## 5.1 What is Inheritance?

Inheritance is an OOP concept in which one class can acquire the properties and methods of another class.

The class that provides its features is called the Parent Class.

The class that receives those features is called the Child Class.

**What does it do?**

- Reuses existing code.
- Reduces code duplication.
- Creates relationships between classes.
- Allows child classes to use parent class methods.

**Why is it used in this project?**

Every employee, manager, and developer has common information such as name, age, employee ID, and salary.

Instead of writing the same code repeatedly, inheritance allows these classes to reuse existing properties and methods.

## 5.2 Parent Class and Child Class

**Code from the project:**

```python
class Employee(Person):
    pass
```

Here:

- `Person` is the Parent Class.
- `Employee` is the Child Class.

Employee inherits the properties and methods of Person.

## 5.3 Multilevel Inheritance

**What is Multilevel Inheritance?**

When one class inherits another class, and a further class inherits that child class, it is called Multilevel Inheritance.

**Why is it used?**

It creates multiple levels of inheritance and allows code to be reused at different levels.

**Code from the project:**

```python
class Person:
    pass

class Employee(Person):
    pass

class Manager(Employee):
    pass

class Developer(Employee):
    pass
```

**Inheritance Structure:**

```text
              Person
                 |
                 |
              Employee
                 |
           +-----+------+
           |            |
        Manager      Developer
```

Explanation:

- Employee inherits Person.
- Manager inherits Employee.
- Developer inherits Employee.

Manager and Developer also receive Person's properties indirectly through Employee.

---

# 6. Encapsulation, Getter and Setter

## 6.1 Encapsulation

**What is Encapsulation?**

Encapsulation is an OOP concept that combines data and methods inside a class and controls how data is accessed or modified.

**What does it do?**

It helps protect important data from accidental direct modification.

**Why is it used in this project?**

Employee ID and salary are important employee details. They are stored using double-underscore attributes.

**Code from the project:**

```python
self.__employee_id = employee_id
self.__salary = float(salary)
```

**Explanation:**

- `__employee_id` stores the employee ID.
- `__salary` stores the employee salary.
- The double underscore activates Python's name-mangling mechanism.

This makes normal direct access using the original attribute names difficult.

**Note:** Python name mangling is not complete security or absolute privacy. It helps avoid accidental access.

## 6.2 Getter Method

**What is a Getter?**

A getter is a method that retrieves and returns the value of an attribute.

**What does it do?**

It provides a way to read an attribute through a method.

**Why is it used in this project?**

To access the private employee ID and salary.

**Code from the project:**

```python
def get_employee_id(self):
    return self.__employee_id

def get_salary(self):
    return self.__salary
```

**Explanation:**

- `get_employee_id()` returns the employee ID.
- `get_salary()` returns the salary.
- `return` sends the stored value back to the calling code.

Example:

```python
employee.get_salary()
```

This returns the employee's salary.

## 6.3 Setter Method

**What is a Setter?**

A setter is a method used to change the value of an attribute.

**What does it do?**

It updates an attribute and can perform validation before saving the new value.

**Why is it used in this project?**

To change employee information while controlling how private attributes are modified.

**Code from the project:**

```python
def set_salary(self, salary):

    if salary < 0:
        raise ValueError("Salary cannot be negative.")

    self.__salary = float(salary)
```

**Explanation:**

1. `set_salary()` receives a new salary.
2. `if salary < 0` checks whether the salary is negative.
3. `raise ValueError()` generates an error if the salary is negative.
4. `float(salary)` converts the salary into a floating-point number.
5. `self.__salary` stores the updated salary.

Example:

```python
employee.set_salary(50000)
```

This updates the salary to 50000.

Another setter in the project:

```python
def set_employee_id(self, employee_id):
    self.__employee_id = employee_id
```

This method updates the employee ID.

---

# 7. Method Overriding and Polymorphism

## 7.1 Method Overriding

**What is Method Overriding?**

Method overriding happens when a child class defines a method with the same name as a method in its parent class.

**What does it do?**

It allows the child class to provide its own implementation of an inherited method.

**Why is it used in this project?**

Person, Employee, Manager, and Developer need to display different types of information.

Therefore, each class has its own `display()` method.

**Code from the project:**

Person:

```python
def display(self):
    print("Person Details:")
```

Employee:

```python
def display(self):
    print("Employee Details:")
```

Manager:

```python
def display(self):
    print("Manager Details:")
```

Developer:

```python
def display(self):
    print("Developer Details:")
```

The method name is the same, but each class has a different implementation.

## 7.2 Polymorphism

**What is Polymorphism?**

Polymorphism means one interface can have different behaviors depending on the object using it.

**What does it do?**

It allows the same method call to work with different types of objects.

**Why is it used in this project?**

The program needs to display Employee, Manager, and Developer information using the same method name.

**Code from the project:**

```python
for employee in self.employees.values():
    employee.display()
```

**Explanation:**

- The loop accesses each employee object.
- `employee.display()` calls that object's display method.
- Python automatically selects the appropriate overridden method.

For example:

| Object | Method Called | Result |
|---|---|---|
| Employee | `display()` | Employee details |
| Manager | `display()` | Manager details |
| Developer | `display()` | Developer details |

This demonstrates polymorphic behavior.

---

# 8. Super Function (`super()`)

**What is `super()`?**

`super()` is a built-in Python function that provides access to methods from a parent class according to the method resolution order.

**What does it do?**

It allows a child class to reuse parent class methods.

**Why is it used in this project?**

The Employee class needs to initialize name and age, which are already handled by the Person class.

Instead of repeating that code, `super()` calls the parent constructor.

**Code from the project:**

```python
class Employee(Person):

    def __init__(self, name="", age=0,
                 employee_id="", salary=0):

        super().__init__(name, age)

        self.__employee_id = employee_id
        self.__salary = float(salary)
```

**Working:**

1. An Employee object is created.
2. Employee's constructor starts.
3. `super().__init__(name, age)` calls Person's constructor.
4. Person initializes name and age.
5. Employee initializes employee ID and salary.

The same approach is used in Manager and Developer to initialize their parent class information.

---

# 9. Python Built-in Functions Used

## What are Built-in Functions?

Built-in functions are functions already provided by Python.

We can use them directly without defining them ourselves or importing an external library.

The following built-in functions are used in this project.

## 9.1 print()

**What is it?**

`print()` displays information on the screen.

**Why is it used?**

To display employee details, menu options, messages, and results.

**Project Example:**

```python
print("Employee created successfully!")
```

Output:

```text
Employee created successfully!
```

## 9.2 input()

**What is it?**

`input()` accepts information from the user through the keyboard.

**Why is it used?**

To collect employee details and menu choices.

**Project Example:**

```python
name = input("Enter Name: ")
```

The user enters a name, and Python stores it in the `name` variable.

## 9.3 int()

**What is it?**

`int()` converts a value into an integer.

An integer is a whole number without a decimal point.

**Why is it used?**

To convert the user's age input into an integer.

**Project Example:**

```python
age = int(input("Enter Age: "))
```

Example:

```text
Input: 25
Output: 25
Data Type: int
```

## 9.4 float()

**What is it?**

`float()` converts a value into a floating-point number.

A floating-point number can contain decimal values.

**Why is it used?**

Salary can contain decimal values, so it is stored as a float.

**Project Example:**

```python
salary = float(input("Enter Salary: "))
```

Example:

```text
Input: 25000
Output: 25000.0
Data Type: float
```

## 9.5 issubclass()

**What is it?**

`issubclass()` checks whether one class inherits from another class.

It returns either `True` or `False`.

**Why is it used?**

To verify inheritance relationships between classes.

**Project Example:**

```python
issubclass(Manager, Employee)
```

Output:

```text
True
```

Because Manager inherits Employee.

Another example:

```python
issubclass(Employee, Person)
```

Output:

```text
True
```

---

# 10. Python Methods Used

## What is a Method?

A method is a function defined inside a class.

Methods are used to perform operations related to objects.

This project uses the following methods.

## 10.1 append()

**What does it do?**

`append()` adds a new item to the end of a list.

**Why is it used?**

To store newly created Person objects in the persons list.

**Project Example:**

```python
self.persons.append(person)
```

The new Person object is added to the list.

## 10.2 get()

**What does it do?**

`get()` retrieves a value from a dictionary using a key.

**Why is it used?**

To search for an employee using Employee ID.

**Project Example:**

```python
employee = self.employees.get(employee_id)
```

If the Employee ID exists, it returns the employee object.

If the key does not exist, it returns `None` by default.

## 10.3 values()

**What does it do?**

`values()` returns a view of all values stored in a dictionary.

**Why is it used?**

To access all employee objects when displaying employee records.

**Project Example:**

```python
self.employees.values()
```

It allows the program to loop through all stored employee objects.

## 10.4 User-Defined Methods

These methods are created by the developer to perform specific application operations.

| Method | Purpose |
|---|---|
| `display()` | Displays object information. |
| `create_person()` | Creates a Person object. |
| `create_employee()` | Creates an Employee object. |
| `create_manager()` | Creates a Manager object. |
| `create_developer()` | Creates a Developer object. |
| `show_details()` | Displays all employees. |
| `search_employee()` | Searches an employee. |
| `update_employee()` | Updates employee information. |
| `delete_employee()` | Deletes an employee. |
| `check_inheritance()` | Checks inheritance relationships. |
| `main()` | Controls application execution. |

---

# 11. Data Structures Used

## 11.1 List

**What is a List?**

A list is a Python data structure that stores multiple items in an ordered collection.

It allows items to be added, removed, and modified.

**Why is it used in this project?**

To store Person objects.

**Code from the project:**

```python
self.persons = []
```

When a new person is created:

```python
self.persons.append(person)
```

The object is added to the list.

## 11.2 Dictionary

**What is a Dictionary?**

A dictionary is a Python data structure that stores information in key-value pairs.

A key is used to access its corresponding value.

**Why is it used in this project?**

To store employee objects using Employee ID as the key.

**Code from the project:**

```python
self.employees = {}
```

When an employee is created:

```python
self.employees[employee_id] = employee
```

Example:

```python
employees = {
    "EMP101": employee_object,
    "EMP102": manager_object,
    "EMP103": developer_object
}
```

Here:

- `EMP101` is a key.
- `employee_object` is its value.

This makes it convenient to search for employees using their IDs.

**Important:** The application checks for duplicate IDs before creating records. The dictionary stores these records only while the program is running.

---

# 12. Control Flow Statements Used

Control flow statements control the order in which program instructions are executed.

## 12.1 if

**What is it?**

`if` checks whether a condition is true.

**Why is it used?**

To check whether an employee ID already exists.

**Project Example:**

```python
if employee_id in self.employees:
    print("Employee ID already exists!")
    return
```

If the ID already exists, the program displays a message and stops that operation.

## 12.2 elif

**What is it?**

`elif` means else if. It checks another condition if the previous condition is false.

**Why is it used?**

To handle different menu options.

**Project Example:**

```python
if choice == "1":
    system.create_person()

elif choice == "2":
    system.create_employee()
```

## 12.3 else

**What is it?**

`else` executes when none of the previous conditions are true.

**Why is it used?**

To handle invalid menu choices.

**Project Example:**

```python
else:
    print("Invalid choice!")
```

## 12.4 for Loop

**What is it?**

A `for` loop repeats a block of code for each item in a collection.

**Why is it used?**

To display all employee records.

**Project Example:**

```python
for employee in self.employees.values():
    employee.display()
```

It accesses each employee object one by one.

## 12.5 while Loop

**What is it?**

A `while` loop repeatedly executes code while its condition remains true.

**Why is it used?**

To keep the application menu running until the user chooses Exit.

**Project Example:**

```python
while True:
    print("Employee Management System")
```

`True` keeps the loop running until a `break` statement stops it.

## 12.6 break

**What is it?**

`break` immediately terminates a loop.

**Why is it used?**

To exit the application when the user selects option 10.

**Project Example:**

```python
elif choice == "10":
    print("Exiting the system.")
    break
```

## 12.7 return

**What is it?**

`return` ends a function and can send a value back to the calling code.

**Why is it used?**

To stop a method when the required employee is not found or an operation cannot continue.

**Project Example:**

```python
if not employee:
    print("Employee not found!")
    return
```

## 12.8 pass

**What is it?**

`pass` is a placeholder statement that performs no operation.

**Why is it used?**

The destructor does not require any cleanup action in this project.

**Project Example:**

```python
def __del__(self):
    pass
```

## 12.9 del

**What is it?**

`del` removes a reference or an item from a collection.

**Why is it used?**

To remove an employee from the dictionary.

**Project Example:**

```python
del self.employees[employee_id]
```

This removes the selected employee's dictionary entry.

---

# 13. Exception Handling

## What is Exception Handling?

Exception handling is a Python mechanism used to handle errors that occur while a program is running.

For example:

- Entering text instead of age.
- Entering an invalid salary.
- Entering a value that cannot be converted into a number.

**Why is it used in this project?**

To display error messages instead of allowing invalid operations to stop the complete menu loop.

## 13.1 try

**What does it do?**

The `try` block contains code that may generate an exception.

**Project Example:**

```python
try:
    age = int(input("Enter Age: "))
```

If the user enters an invalid number, Python may raise a ValueError.

## 13.2 except

**What does it do?**

The `except` block handles an exception generated inside the `try` block.

**Project Example:**

```python
except ValueError:
    print("Invalid input! Please enter correct values.")
```

This handles ValueError exceptions.

## 13.3 Exception as e

**What does it do?**

It catches other standard exceptions and stores the exception object in a variable called `e`.

**Project Example:**

```python
except Exception as e:
    print("Error:", e)
```

This displays the error information.

## 13.4 raise

**What does it do?**

`raise` manually generates an exception.

**Why is it used?**

To reject negative salary values inside the salary setter.

**Project Example:**

```python
if salary < 0:
    raise ValueError("Salary cannot be negative.")
```

---

# 14. Main Function and Program Execution

## What is main()?

`main()` is a user-defined function that controls the main execution of the application.

**Why is it used?**

It keeps the application's starting logic organized in one place.

**Project Example:**

```python
def main():

    system = EmployeeManagementSystem()

    while True:
        # Display menu
        # Accept user choice
        # Perform selected operation
        pass
```

## What is `__name__`?

`__name__` is a special Python variable.

When a Python file is executed directly, its value is `"__main__"`.

**Why is it used?**

To ensure that the main function runs when the file is executed directly.

**Project Example:**

```python
if __name__ == "__main__":
    main()
```

This checks whether the current file is being executed directly.

If the condition is true, the `main()` function starts the application.

---

# 15. Complete Project Workflow

Let's understand how the complete application works.

### Step 1: Start the Application

```python
system = EmployeeManagementSystem()
```

An object of the EmployeeManagementSystem class is created.

Its constructor initializes:

```python
self.employees = {}
self.persons = []
```

### Step 2: Display Menu

The application displays all available operations.

### Step 3: Accept User Choice

```python
choice = input("Enter your choice: ")
```

The program accepts the user's selection.

### Step 4: Execute Selected Operation

The `if`, `elif`, and `else` statements decide which method should run.

For example:

```python
if choice == "2":
    system.create_employee()
```

This calls the employee creation method.

### Step 5: Collect Employee Information

The program asks for:

- Name
- Age
- Employee ID
- Salary

### Step 6: Check Employee ID

```python
if employee_id in self.employees:
    print("Employee ID already exists!")
    return
```

The program checks whether the entered ID is already registered.

### Step 7: Create Employee Object

```python
employee = Employee(name, age, employee_id, salary)
```

An Employee object is created and initialized.

### Step 8: Store Employee Record

```python
self.employees[employee_id] = employee
```

The employee object is stored in the dictionary.

### Step 9: Display Employee Details

```python
employee.display()
```

The employee's information is displayed.

### Step 10: Continue or Exit

The menu appears again.

When the user selects option 10, the `break` statement terminates the loop.

---

# 16. Project Folder Structure

```text
Employee-Management-System/
│
├── main.py
│
└── README.md
```

**main.py**

Contains all Python classes, constructors, methods, functions, and application logic.

**README.md**

Contains project introduction, technology details, OOP concepts, function explanations, and instructions.

---

# 17. How to Run the Project

## Requirements

- Python 3 installed on the computer.
- Visual Studio Code or another Python-supported editor.
- Command Prompt or Terminal.

No external Python packages are required.

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Open the Project Folder

```bash
cd Employee-Management-System
```

### Step 3: Run the Program

```bash
python main.py
```

---

# 18. Current Project Limitations

The current version has the following limitations:

1. Employee records are stored in memory and are lost when the application terminates.
2. No database is connected.
3. No graphical user interface is available.
4. Age validation is not implemented.
5. Negative salary validation is implemented in the setter, but not in the initial constructor.
6. Updating an Employee ID does not automatically update its dictionary key.
7. Person records are stored separately from employee records.

---

# 19. What I Learned From This Project

Through this project, I learned and practiced:

- Python Classes and Objects.
- Constructors and Destructors.
- Single and Multilevel Inheritance.
- Encapsulation.
- Getters and Setters.
- Method Overriding.
- Polymorphism.
- Parent Class Access using `super()`.
- Python Built-in Functions.
- Lists and Dictionaries.
- Conditional Statements.
- Loops.
- Exception Handling.
- Menu-driven application development.

---

# 20. About the Developer

**Afzal Shaikh**

Python Learner | Object-Oriented Programming

This project was developed as a practical learning project to understand and implement Python Object-Oriented Programming concepts.

---

**Thank you for visiting my Employee Management System!**

⭐ If you find this project useful, consider giving it a star on GitHub.
