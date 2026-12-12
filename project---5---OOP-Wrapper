
class Person:
    def __init__(self, name="", age=0):
        self.name = name
        self.age = age

    def display(self):
        print("\nPerson Details:")
        print("Name:", self.name)
        print("Age:", self.age)




class Employee(Person):

    def __init__(self, name="", age=0, employee_id="", salary=0):
        super().__init__(name, age)
        self.__employee_id = employee_id
        self.__salary = float(salary)

    # Getter and Setter for Employee ID
    def get_employee_id(self):
        return self.__employee_id

    def set_employee_id(self, employee_id):
        self.__employee_id = employee_id

    # Getter and Setter for Salary
    def get_salary(self):
        return self.__salary

    def set_salary(self, salary):
        if salary < 0:
            raise ValueError("Salary cannot be negative.")
        self.__salary = float(salary)

    # Display Method
    def display(self):
        print("\nEmployee Details:")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.__employee_id)
        print("Salary: Rs.", self.__salary)

    # Destructor
    def __del__(self):
        # No external resources need cleanup.
        pass




class Manager(Employee):

    def __init__(self, name="", age=0, employee_id="",
                 salary=0, department=""):
        super().__init__(name, age, employee_id, salary)
        self.department = department

    def display(self):
        print("\nManager Details:")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.get_employee_id())
        print("Salary: Rs.", self.get_salary())
        print("Department:", self.department)


class Developer(Employee):

    def __init__(self, name="", age=0, employee_id="",
                 salary=0, programming_language=""):
        super().__init__(name, age, employee_id, salary)
        self.programming_language = programming_language

    def display(self):
        print("\nDeveloper Details:")
        print("Name:", self.name)
        print("Age:", self.age)
        print("Employee ID:", self.get_employee_id())
        print("Salary: Rs.", self.get_salary())
        print("Programming Language:", self.programming_language)



class EmployeeManagementSystem:

    def __init__(self):
        self.employees = {}
        self.persons = []

    # Create Person
    def create_person(self):
        name = input("Enter Name: ")
        age = int(input("Enter Age: "))

        person = Person(name, age)
        self.persons.append(person)

        print("\nPerson created successfully!")
        person.display()

    # Create Employee
    def create_employee(self):
        name = input("Enter Name: ")
        age = int(input("Enter Age: "))
        employee_id = input("Enter Employee ID: ")

        if employee_id in self.employees:
            print("Employee ID already exists!")
            return

        salary = float(input("Enter Salary: "))

        employee = Employee(name, age, employee_id, salary)
        self.employees[employee_id] = employee

        print("\nEmployee created successfully!")
        employee.display()

    # Create Manager
    def create_manager(self):
        name = input("Enter Name: ")
        age = int(input("Enter Age: "))
        employee_id = input("Enter Employee ID: ")

        if employee_id in self.employees:
            print("Employee ID already exists!")
            return

        salary = float(input("Enter Salary: "))
        department = input("Enter Department: ")

        manager = Manager(
            name, age, employee_id, salary, department
        )

        self.employees[employee_id] = manager

        print("\nManager created successfully!")
        manager.display()

    # Create Developer
    def create_developer(self):
        name = input("Enter Name: ")
        age = int(input("Enter Age: "))
        employee_id = input("Enter Employee ID: ")

        if employee_id in self.employees:
            print("Employee ID already exists!")
            return

        salary = float(input("Enter Salary: "))
        language = input("Enter Programming Language: ")

        developer = Developer(
            name, age, employee_id, salary, language
        )

        self.employees[employee_id] = developer

        print("\nDeveloper created successfully!")
        developer.display()

    # Show All Details
    def show_details(self):
        if not self.employees:
            print("\nNo employee records found!")
            return

        print("\n========== ALL EMPLOYEE DETAILS ==========")

        for employee in self.employees.values():
            employee.display()
            print("------------------------------------------")

    # Search Employee
    def search_employee(self):
        employee_id = input("Enter Employee ID to search: ")

        employee = self.employees.get(employee_id)

        if employee:
            employee.display()
        else:
            print("Employee not found!")

    # Update Employee
    def update_employee(self):
        employee_id = input("Enter Employee ID to update: ")

        employee = self.employees.get(employee_id)

        if not employee:
            print("Employee not found!")
            return

        print("\n1. Update Name")
        print("2. Update Age")
        print("3. Update Salary")

        choice = input("Enter your choice: ")

        if choice == "1":
            employee.name = input("Enter New Name: ")

        elif choice == "2":
            employee.age = int(input("Enter New Age: "))

        elif choice == "3":
            salary = float(input("Enter New Salary: "))
            employee.set_salary(salary)

        else:
            print("Invalid choice!")
            return

        print("\nEmployee updated successfully!")
        employee.display()

    # Delete Employee
    def delete_employee(self):
        employee_id = input("Enter Employee ID to delete: ")

        if employee_id in self.employees:
            del self.employees[employee_id]
            print("\nEmployee deleted successfully!")
        else:
            print("Employee not found!")

    # Check Inheritance
    def check_inheritance(self):
        print("\n========== INHERITANCE CHECK ==========")

        print(
            "Is Manager subclass of Employee?",
            issubclass(Manager, Employee)
        )

        print(
            "Is Developer subclass of Employee?",
            issubclass(Developer, Employee)
        )

        print(
            "Is Employee subclass of Person?",
            issubclass(Employee, Person)
        )


def main():

    system = EmployeeManagementSystem()

    print("\n==========================================")
    print("       EMPLOYEE MANAGEMENT SYSTEM")
    print("==========================================")

    while True:

        print("\nChoose an operation:")
        print("1. Create a Person")
        print("2. Create an Employee")
        print("3. Create a Manager")
        print("4. Create a Developer")
        print("5. Show All Details")
        print("6. Search Employee")
        print("7. Update Employee")
        print("8. Delete Employee")
        print("9. Check Inheritance")
        print("10. Exit")

        choice = input("\nEnter your choice: ")

        try:
            if choice == "1":
                system.create_person()

            elif choice == "2":
                system.create_employee()

            elif choice == "3":
                system.create_manager()

            elif choice == "4":
                system.create_developer()

            elif choice == "5":
                system.show_details()

            elif choice == "6":
                system.search_employee()

            elif choice == "7":
                system.update_employee()

            elif choice == "8":
                system.delete_employee()

            elif choice == "9":
                system.check_inheritance()

            elif choice == "10":
                print("\nExiting the system.")
                print("Thank you for using Employee Management System!")
                break

            else:
                print("\nInvalid choice! Please try again.")

        except ValueError:
            print("\nInvalid input! Please enter correct values.")

        except Exception as e:
            print("\nError:", e)



if __name__ == "__main__":
    main()

