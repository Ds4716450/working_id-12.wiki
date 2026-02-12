**Python Calculator**
Overview``````

This project is a simple calculator written in Python. It performs basic arithmetic operations:
1. 1. 1. Addition
1. 1. 1. Subtraction
1. 1. 1. Multiplication
1. 1. 1. Division> > > 

# This calculator takes input from the user and shows the result.

Features

Easy to use

Supports basic arithmetic operations

User input based

Beginner-friendly code

Uses functions for better structure

Python Code
# Simple Calculator in Python

# Function for addition
def add(a, b):
    return a + b

# Function for subtraction
def subtract(a, b):
    return a - b

# Function for multiplication
def multiply(a, b):
    return a * b

# Function for division
def divide(a, b):
    if b == 0:
        return "Error: Division by zero not allowed"
    return a / b


# Main program
print("Simple Calculator")
print("1. Add")
print("2. Subtract")
print("3. Multiply")
print("4. Divide")

# Take user choice
choice = input("Enter choice (1/2/3/4): ")

# Take numbers from user
num1 = float(input("Enter first number: "))
num2 = float(input("Enter second number: "))

# Perform operation
if choice == '1':
    result = add(num1, num2)
    print("Result:", result)

elif choice == '2':
    result = subtract(num1, num2)
    print("Result:", result)

elif choice == '3':
    result = multiply(num1, num2)
    print("Result:", result)

elif choice == '4':
    result = divide(num1, num2)
    print("Result:", result)

else:
    print("Invalid choice")

Code Explanation
1. Function Definition

We create separate functions for each operation.

Example:

def add(a, b):
    return a + b


Explanation:

def → used to define function

add → function name

a, b → parameters

return → sends result back

2. Division Safety Check
if b == 0:
    return "Error: Division by zero not allowed"


Explanation:

Division by zero is not allowed

This prevents program crash

3. Display Menu
print("1. Add")
print("2. Subtract")
print("3. Multiply")
print("4. Divide")


Explanation:

Shows options to user

4. User Input
choice = input("Enter choice (1/2/3/4): ")


Explanation:

Takes operation choice from user

num1 = float(input("Enter first number: "))


Explanation:

Takes number input

Converts to float (decimal number)

5. Conditional Logic
if choice == '1':
    result = add(num1, num2)


Explanation:

Calls correct function based on user choice

6. Output Result
print("Result:", result)


Explanation:

Displays final answer

Example Run
Simple Calculator
1. Add
2. Subtract
3. Multiply
4. Divide
Enter choice (1/2/3/4): 1
Enter first number: 10
Enter second number: 5
Result: 15.0

Learning Concepts Used

Functions

User input

Conditional statements

Error handling

Code structure

Conclusion

This calculator is useful for beginners to understand:

Python functions

Program flow

Basic arithmetic operations

User interaction
