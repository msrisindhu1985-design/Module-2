# Functions in Python: Modulo Calculator

## 🎯 Aim
To write a Python program that defines a function which accepts two values and returns their **modulo** using the `%` operator.

## 🧠 Algorithm
1. Define a function called `result` that takes two arguments `a` and `b`.
2. Inside the function, compute the modulo using `a % b`.
3. Print the result of the modulo operation.
4. Get two integer inputs from the user.
5. Call the `result` function with the user-provided values.

## 🧾 Program
```
# Define a function to compute and print the modulo
def result(a, b):
    mod = a % b
    print("Modulo:", mod)

# Get two integer inputs from the user
num1 = int(input("Enter first number: "))
num2 = int(input("Enter second number: "))

# Call the function with user-provided values
result(num1, num2)
```

## Output
Enter first number: 17
Enter second number: 5
Modulo: 2

## Result
Thus, the Python program to define a result() function that computes and prints the modulo of two user-provided integers using the % operator has been executed successfully, and the output was verified.

