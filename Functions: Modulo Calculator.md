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
def result(a, b):
    return a % b


a = int(input("Enter first integer: "))
b = int(input("Enter second integer: "))

output = result(a, b)
print("Modulo:", output)
```

## Output
```
Enter first integer: 17
Enter second integer: 5
Modulo: 2
```
## Result
Thus, a Python program defining a function result(a, b) that computes and returns the modulo of two numbers using the % operator was written and verified with user input.
