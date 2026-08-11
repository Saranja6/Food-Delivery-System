# 🍕 Food Delivery System

A simple **Java console-based Food Delivery System** developed to demonstrate fundamental **Object-Oriented Programming (OOP)** concepts.

The application allows users to select a food item, customize their order, view order details, and calculate the total cost.

## 📌 Features

* 🍕 **Pizza Order**

  * Base price: 1200
  * Extra topping: 200 per topping
  * Delivery time: 12 minutes

* 🥪 **Sandwich Order**

  * Base price: 600
  * Extra filling: 150 per filling
  * Delivery time: 20 minutes

* 🥗 **Salad Order**

  * Base price: 500
  * Large salad: 10% discount
  * Small salad: No discount
  * Delivery time: 50 minutes

* 💰 Calculates the final order cost

* 📋 Displays order details

* ⏱️ Displays estimated delivery time

* ❌ Handles invalid food selections

## 🛠️ Technologies Used

* **Java**
* **Java Scanner**
* **Object-Oriented Programming (OOP)**

## 🧑‍💻 OOP Concepts Used

### 1. Abstraction

The `Foodorder` class is declared as an abstract class and contains abstract methods:

```java
abstract void calculateTotalcost();
abstract void getOrderdetails();
```

### 2. Inheritance

The following classes inherit from `Foodorder`:

```text
Foodorder
├── Pizzaorder
├── Sandwitchorder
└── Saladorder
```

### 3. Encapsulation

Food-specific properties such as `extraTopping`, `extrafilling`, and `isLarge` are declared as `private`.

### 4. Method Overriding

Each child class provides its own implementation of:

* `calculateTotalcost()`
* `getOrderdetails()`

### 5. Constructor

Constructors are used to initialize the food name, base price, delivery time, and additional order options.

### 6. Polymorphism

The abstract methods defined in the parent class are implemented differently by each child class according to the type of food order.

## 📂 Project Structure

```text
Food-Delivery-System/
│
├── Fooddelivery.java
└── README.md
```

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repository-name.git
```

### 2. Navigate to the project folder

```bash
cd Food-Delivery-System
```

### 3. Compile the Java program

```bash
javac Fooddelivery.java
```

### 4. Run the program

```bash
java Fooddelivery
```

## 🖥️ Sample Usage

### Pizza

```text
Type of the food you want to order: Pizza
Enter number of extraTopping in pizza: 2

Details of your order
Ordered foodname: Pizza
Baseprice: 1200.0
Order Deliverytime in minutes: 12
Total cost of your Pizzaorder: 1600.0
```

### Sandwich

```text
Type of the food you want to order: Sandwitch
Enter number of extrafilling in pizza: 2

Details of your order
Ordered foodname: Sandwitch
Baseprice: 600.0
Order Deliverytime in minutes: 20
Total cost of your Sandwitchorder: 900.0
```

### Salad

```text
Type of the food you want to order: Salad
Is you want your salad portion large or small: large

Details of your order
Ordered foodname: Salad
Baseprice: 500.0
Order Deliverytime in minutes: 50
Total cost of your Saladorder: 450.0
```

## ⚠️ Note

The current program is a basic console application created for practicing Java and OOP concepts. It can be extended in the future with features such as:

* Multiple food orders
* User login
* Order history
* Payment processing
* Menu management
* Better input validation
* GUI or web interface

## 👨‍💻 Author

Developed as a Java **Object-Oriented Programming practice project**.

⭐ If you find this project useful, feel free to star the repository!

GitHub profile:https://github.com/Saranja6<br>
Linkedin Profile:https://www.linkedin.com/in/saranja-jeyaradnarajah-94a8353ba?utm_source=share_via&utm_content=profile&utm_medium=member_android
