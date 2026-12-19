# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program

a = int(input("Enter an integer: "))

if a % 2 == 0:
   
   print("EVEN")


else:
  
   print("ODD")

## Output
Input: 4 → Output: EVEN (since 4 % 2 == 0)

Input: 7 → Output: ODD (since 7 % 2 != 0)

## Result
The program successfully reads an integer and uses an if...else conditional with the modulo operator (%) to determine whether it is even or odd.
