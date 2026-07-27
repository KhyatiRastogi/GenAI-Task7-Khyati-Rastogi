## ASSIGNMENT - 7 (OOPS with Python)

## TASK 1 : BASIC CLASS AND OBJECT CREATION

### -> Created a class - Product
### -> Attributes - name, price,category
### -> instance method - get_info(): prints product details
### -> Extra - apply_discount(): return discounted price

## TASK 2 : CONSTRUCTOR & ENCAPSULATION

### -> Modified the Product class
### -> Made price a private attribute (__price)
### -> Created getter method - get_price()
#### Allows access to price
### -> Created setter method - set_price(new_price)
#### Allows modification in prices
### -> Extra - Updated price only if the new price is greater than 0

## TASK 3 : INHERITANCE (SINGLE-LEVEL)

### -> Created a subclass - ElectronicProduct
### -> Inherited from the Product class
### -> Added attribute - warranty_years
### -> Overrode the get_info() method to include warranty information
### -> Extra - Demonstrated inheritance and method overriding using an object

## TASK 4 : POLYMORPHISM

### -> Created two subclasses of the Superclass (Product) - Laptop and Mobile
### -> Inherited both classes from Product
### -> Overrode the get_info() method in each class
### -> Extra - Demonstrated polymorphism by calling get_info() using a loop

## TASK 5 : ABSTRACTION (USING ABSTRACT BASE CLASS)

### -> Created an abstract class - Payment
### -> Defined an abstract method - process_payment(amount)
### -> Created subclasses - CreditCardPayment and UPIPayment
### -> Overrode the process_payment() method in both subclasses
### -> Extra - Tested all classes to demonstrate abstraction
### -> Created object of each class and called the same method process_payment() for each object.

## TASK 6 : MAGIC METHODS & OPERATOR OVERLOADING

### -> Modified the Product class
### -> Implemented __str__() to display product details in a readable format
### -> Implemented __add__() to return the combined price of two Product objects
### -> Extra - Demonstrated operator overloading by adding two Product objects

## TASK 7 : SIMPLE INVENTORY SYSTEM (OOP)

### -> Created three classes - Product, Inventory and Store
### -> Inventory stores a list of Product objects
### -> Store contains an Inventory object to manage products
### -> Implemented methods to add, remove, display products and calculate total inventory value
### -> Created a Store object 
### -> Added 3 products using loop
### -> Displayed the total items and value in the inventory of that store
### -> Combined prices of two products using operator overloading

## How to Run

### 1. Extract the ZIP folder.
### 2. Open the project folder in **Jupyter Notebook**, **Visual Studio Code**, or any IDE that supports `.ipynb` files.
### 3. Open the notebook corresponding to the required task.
### 4. Run all cells sequentially.

