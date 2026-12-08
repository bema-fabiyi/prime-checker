# Prime Number Checker

## Description
A C++ program that determines whether an integer entered by the user is a prime number.

## Prerequisites
Ensure you have a C++ compiler installed:

Windows & Linux: GCC

macOS: Clang (Xcode Command Line Tools)

## How to Run
### macOS
Compile the program:

`clang++ main.cpp -o prime_checker`

Run the executable:

`./prime_checker`

### Windows & Linux
Compile and link the program:

`g++ main.cpp -o prime_checker`

Run the executable:

`./prime_checker`

## Functionality
- Prompts the user to enter an integer.
- Validates the input to check whether the entered value is a valid integer.
- If the input is invalid, displays an error message
- If input is valid, checks whether the input is less than or equal to 1. If so, it classifies the number as non-prime.
- Iterates through numbers starting from 2 up to one less than the input number.
- Uses the modulus operator (%) to determine whether the input number is divisible by any of these numbers.
- If a divisor is found, the program identifies the number as non-prime and terminates the loop.
- Displays whether the entered number is prime or not.


