# Multilevel Inheritance Example in Python

This Python project demonstrates the concept of **Multilevel Inheritance** to collect and display the **name**, **age**, and **location** of a person.

## 🎯 Aim

To write a Python program that uses multilevel inheritance to get and display a person’s name, age, and location.

## 🧠 Algorithm

1. **Parent Class**  
   - `__init__(name)` initializes the `name` attribute.  
   - `getName()` returns the `name`.

2. **Child Class (inherits Parent)**  
   - `__init__(name, age)` initializes `name` using `super()` and adds `age`.  
   - `getAge()` returns the `age`.

3. **Grandchild Class (inherits Child)**  
   - `__init__(name, age, location)` initializes `name` and `age` using `super()` and adds `location`.  
   - `getLocation()` returns the `location`.

4. **Input & Output**  
   - Take user input for name, age, and location.  
   - Create an instance of `Grandchild`.  
   - Print all details using class methods.

## Program
<img width="907" height="577" alt="Screenshot 2026-12-16 122759" src="https://github.com/user-attachments/assets/7ea41588-1ea7-4202-84f5-2981789e573a" />


## Sample Output
<img width="542" height="230" alt="Screenshot 2026-12-16 122804" src="https://github.com/user-attachments/assets/238edd1d-22a4-4f26-b131-45aec7672b90" />

## RESULT
Thus, the program is executed successfully.
