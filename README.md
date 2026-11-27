# Hotel Housekeeping Shift Allocator

## About the Project

The Hotel Housekeeping Shift Allocator is a C++ project developed to manage employee details in a hotel housekeeping department. It allows the user to add employees, view records, search for a particular employee, update shift and floor details, and keep employee records stored in a file.

The project was developed in phases as part of the C++ minor project, with each phase building upon the previous one.

## Features

- Add new housekeeping employees.
- Display all employee records.
- Search employees using their Employee ID.
- Display the total number of employees.
- Update an employee's shift and floor number.
- Store employee records permanently using binary file handling.
- Prevent duplicate Employee IDs.
- Validate employee details.

## Technologies Used

- C++
- Object-Oriented Programming (OOP)
- Binary File Handling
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

Initially, the employee records were managed in memory.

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

## Project Structure

```text
HotelHousekeepingShiftAllocator/
│
├── src/
│   └── main.cpp
│
├── data/
│   └── employees.dat
│
├── docs/
│
├── tests/
│
└── README.md
```

## Binary File

The program stores employee records in `employees.dat`. The file is used to save employee details so that the records remain available even after the program is closed.

## Learning Outcomes

Through this project, I learned how to use classes, objects, functions, arrays, input validation and file handling in C++. I also learned how binary files can be used to store records permanently and how existing records can be searched and updated.

## Conclusion

The Hotel Housekeeping Shift Allocator provides a basic way to manage housekeeping employee records. The project started with simple record management and was later extended with binary file handling to make the records persistent. Each phase improved the existing program while keeping the overall structure of the project consistent.
