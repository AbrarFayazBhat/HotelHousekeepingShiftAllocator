# Hotel Housekeeping Shift Allocator

## About the Project

The Hotel Housekeeping Shift Allocator is a C++ project developed to manage employee details in a hotel housekeeping department. It allows the user to add employees, view records, search for a particular employee, update employee details, delete records and store employee information permanently using file handling.

The project was developed in phases as part of the C++ minor project. Each phase extends the existing program by introducing new concepts and improving its functionality.

## Features

- Add new housekeeping employees.
- Display all employee records.
- Search employees using their Employee ID.
- Display the total number of employees.
- Update an employee's shift and floor number.
- Delete employee records.
- Display employee records sorted by Employee ID.
- Store employee records permanently using binary file handling.
- Prevent duplicate Employee IDs.
- Validate employee details.
- Use inheritance and runtime polymorphism.

## Technologies Used

- C++
- Object-Oriented Programming (OOP)
- Binary File Handling
- Inheritance and Polymorphism
- Exception Handling and Templates
- Standard Template Library (STL)
- Visual Studio Code / Code Editor
- GCC Compiler

## Project Development

### CA1 – Design and Create

The first phase focused on creating the basic structure of the project using classes and object-oriented programming concepts.

Features developed in CA1:

- Employee details management.
- Adding employee records.
- Displaying employee records.
- Searching employee records.
- Counting employee records.
- Basic input validation.

Initially, employee records were managed in memory using arrays of objects.

### CA2 – Persist and Search

In CA2, the project was extended to store employee records permanently using binary file handling.

New improvements in CA2:

- Permanent storage of employee records in `employees.dat`.
- Reading employee records from a binary file.
- Searching employees directly from the file.
- Updating employee shift and floor details.
- Checking duplicate employee IDs through file handling.
- Counting records stored in the file.

The existing CA1 functionality was retained and extended.

### CA3 – Advanced Object-Oriented Programming

In CA3, the project was further extended by introducing additional object-oriented programming concepts and employee record management functionality.

New improvements in CA3:

- Deleting employee records using file handling.
- Using a temporary file (`temp.dat`) while deleting records.
- Introducing inheritance through the `Housekeeper` class derived from the `Employee` class.
- Using virtual functions to support runtime polymorphism.
- Implementing function overriding in the derived class.
- Using a virtual destructor.

These additions improved the program's