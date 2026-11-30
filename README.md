# OS Assignment 2: Basic Forks and C Style Development

## Description

Course: CSE233 Operating Systems, Alamein International University.

This project contains the C code examples from Lab 5 and explains what each one does:

* `process\_creation.c` shows process creation with the `fork()` system call (Exercise 1)
* `file1.c` and `file2.c` are two C files linked into one program, to show the role of the linker (Exercise 5)
* `simple\_program.c` is a simple program inspected with `ldd`, to show the role of the loader (Exercise 6)

A Makefile compiles each example. The written answers, including the explanation of the linker and the loader, are in `answers.txt`.

## Visuals

Screenshots of compiling and running the programs are in the `screenshots` folder.

## Installation

Requirements: Ubuntu (Linux), gcc and make.

&#x20;   sudo apt install gcc
    sudo apt install make


Download or clone the repository:

&#x20;   git clone https://github.com/habiba-khalid/os-assignment2.git
    cd os-assignment2


## Usage

Compile all the examples:

&#x20;   make


Run all the programs (this also runs `ldd` on `simple\_program`):

&#x20;   make run


Expected output (the PIDs will be different on each run, and the parent and child lines can appear in either order):

&#x20;   This is the child process. PID: 1235
    This is the parent process. PID: 1234
    Hello from file1!
    This is a simple program.


Files:

|File|Purpose|
|-|-|
|`process\_creation.c`|Exercise 1: fork()|
|`file1.c`, `file2.c`|Exercise 5: linker|
|`simple\_program.c`|Exercise 6: loader and ldd|
|`Makefile`|Compiles and runs the examples|
|`answers.txt`|Written answers|
|`LICENSE`|MIT License|

## Support

For questions about this project, open an issue on this repository.

## Contributing

This is a student assignment for learning purposes. Suggestions are welcome through issues.

## Authors and acknowledgment

Author: Habiba Khalid. The code examples come from the CSE233 Lab 5 material, Alamein International University.

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Project status

Completed as a course assignment.

