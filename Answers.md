
---

## Student Information

**Admission Number:** 191250
**Name:** Ng'ang'a Allan Ngugi
**Class:** 2.2C

---

# Question 1: Database Normalization and Models (4 marks)

## Normalization Process

### Step 1: Unnormalized Table (Original Data)

| orderId | customerName | customerEmail    | productName | productPrice | productCategory    | quantity | orderDate |
|---------|--------------|------------------|-------------|--------------|-------------------|----------|-----------|
| 1       | Alice Jones  | alice@gmail.com  | Laptop      | 95000        | Electronics       | 1        | 2024-11-02 |
| 2       | Bob Kim      | bob@gmail.com    | T-shirt     | 1200         | Clothing          | 2        | 2024-11-03 |
| 3       | Alice Jones  | alice@gmail.com  | Mouse       | 1500         | Electronics       | 1        | 2024-11-04 |
| 4       | Mary Oloo    | mary@gmail.com   | Laptop      | 95000        | Electronics       | 1        | 2024-11-04 |
| 5       | Bob Kim      | bob@gmail.com    | Blender     | 6800         | Home Appliance    | 1        | 2024-11-05 |

### Problems Identified

- **Redundant customer data**: Alice Jones and Bob Kim appear multiple times
- **Redundant product data**: Laptop appears multiple times
- **Data integrity issues**: If customer email changes, need to update multiple rows
- **Storage inefficiency**: Duplicate data wastes storage space

### Step 2: First Normal Form (1NF) - Eliminate Repeating Groups

The table is already in 1NF (each cell contains atomic values, no repeating groups).

### Step 3: Second Normal Form (2NF) - Remove Partial Dependencies

**Functional Dependencies Identified:**
- `orderId → orderDate` (orderId determines orderDate)
- `customerEmail → customerName` (customerEmail determines customerName)
- `productName → productPrice, productCategory` (productName determines productPrice and productCategory)
- `orderId, productName → quantity` (orderId and productName together determine quantity)

Since orderId is the primary key, we need to separate:
1. Customer information (depends on customerEmail, not orderId)
2. Product information (depends on productName, not orderId)
3. Order information (depends on orderId)

### Step 4: Third Normal Form (3NF) - Remove Transitive Dependencies

All non-key attributes must depend only on the primary key, not on other non-key attributes.

## Final Normalized Tables

### Table 1: customers

| customer_id (PK) | customer_name | customer_email    |
|------------------|---------------|-------------------|
| 1                | Alice Jones   | alice@gmail.com   |
| 2                | Bob Kim       | bob@gmail.com     |
| 3                | Mary Oloo     | mary@gmail.com    |

**Data Types:**
- `customer_id`: INTEGER (Primary Key, Auto-increment)
- `customer_name`: VARCHAR(100) (NOT NULL)
- `customer_email`: VARCHAR(100) (NOT NULL, UNIQUE)

### Table 2: products

| product_id (PK) | product_name | product_price | product_category |
|-----------------|--------------|---------------|------------------|
| 1               | Laptop       | 95000         | Electronics      |
| 2               | T-shirt      | 1200          | Clothing         |
| 3               | Mouse        | 1500          | Electronics      |
| 4               | Blender      | 6800          | Home Appliance   |

**Data Types:**
- `product_id`: INTEGER (Primary Key, Auto-increment)
- `product_name`: VARCHAR(100) (NOT NULL)
- `product_price`: DECIMAL/FLOAT (NOT NULL)
- `product_category`: VARCHAR(50) (NOT NULL)

### Table 3: orders

| order_id (PK) | customer_id (FK) | product_id (FK) | quantity | order_date |
|---------------|------------------|-----------------|----------|------------|
| 1             | 1                | 1               | 1        | 2024-11-02 |
| 2             | 2                | 2               | 2        | 2024-11-03 |
| 3             | 1                | 3               | 1        | 2024-11-04 |
| 4             | 3                | 1               | 1        | 2024-11-04 |
| 5             | 2                | 4               | 1        | 2024-11-05 |

**Data Types:**
- `order_id`: INTEGER (Primary Key, Auto-increment)
- `customer_id`: INTEGER (Foreign Key → customers.customer_id, NOT NULL)
- `product_id`: INTEGER (Foreign Key → products.product_id, NOT NULL)
- `quantity`: INTEGER (NOT NULL)
- `order_date`: DATE (NOT NULL)

### Relationships

1. **Customer to Order**: One-to-Many (One customer can have many orders)
2. **Product to Order**: One-to-Many (One product can appear in many orders)

---

## Customer Model (2 Marks)

The Customer model represents the customers table and stores unique customer information to eliminate redundancy.

**Attributes:**
- `customer_id` (int): Primary key, unique identifier for each customer
- `customer_name` (str): Name of the customer
- `customer_email` (str): Email address of the customer (unique)

**Relationships:**
- Has many orders (One-to-Many relationship with Order)

**Methods:**
- `add_order(order)`: Add an order to this customer's order list
- `get_orders()`: Get all orders for this customer

---

## Product Model (2 Marks)

The Product model represents the products table and stores unique product information to eliminate redundancy.

**Attributes:**
- `product_id` (int): Primary key, unique identifier for each product
- `product_name` (str): Name of the product
- `product_price` (float): Price of the product
- `product_category` (str): Category of the product

**Relationships:**
- Has many orders (One-to-Many relationship with Order)

**Methods:**
- `add_order(order)`: Add an order to this product's order list
- `get_orders()`: Get all orders for this product

---

## Relationship Methods (2 Marks)

### Customer ↔ Order Relationship (One-to-Many)

- **Customer model has**: `orders` list and `add_order()` method
- **Order model has**: `customer` reference, `set_customer()` and `get_customer()` methods

**Usage Example:**
```python
customer = Customer(1, "Alice Jones", "alice@gmail.com")
order = Order(1, 1, 1, 1, "2024-11-02")
order.set_customer(customer)  # Establishes bidirectional relationship
customer.get_orders()  # Returns list of orders for this customer
```

### Product ↔ Order Relationship (One-to-Many)

- **Product model has**: `orders` list and `add_order()` method
- **Order model has**: `product` reference, `set_product()` and `get_product()` methods

**Usage Example:**
```python
product = Product(1, "Laptop", 95000, "Electronics")
order = Order(1, 1, 1, 1, "2024-11-02")
order.set_product(product)  # Establishes bidirectional relationship
product.get_orders()  # Returns list of orders for this product
```

### Complete Relationship Setup

```python
customer = Customer(1, "Alice Jones", "alice@gmail.com")
product = Product(1, "Laptop", 95000, "Electronics")
order = Order(1, 1, 1, 1, "2024-11-02")

order.set_customer(customer)  # Links order to customer
order.set_product(product)    # Links order to product

# Now you can navigate relationships:
order.get_customer()  # Returns Customer object
order.get_product()   # Returns Product object
customer.get_orders() # Returns [order]
product.get_orders()  # Returns [order]
```

---

# Question 2: Object-Oriented Programming Concepts in Python (10 marks)

## 1. Encapsulation (2.5 Marks)

### Description

Encapsulation is the bundling of data (attributes) and methods (functions) that operate on that data into a single unit called a class. It also involves hiding the internal implementation details and restricting direct access to certain components, typically using private attributes and methods.

In Python, encapsulation is achieved using:
- **Public attributes/methods**: Accessible from anywhere
- **Protected attributes/methods**: Prefixed with single underscore `_` (convention - should not be accessed directly)
- **Private attributes/methods**: Prefixed with double underscore `__` (cannot be accessed directly)

**Benefits:**
- Data protection and validation
- Controlled access to class internals
- Easier maintenance and modification

### Python Example

The `BankAccount` class demonstrates encapsulation:

- `account_number`: Public attribute (accessible from anywhere)
- `__balance`: Private attribute (encapsulated - cannot be accessed directly)
- `_transaction_count`: Protected attribute (convention - should not be accessed directly)

**Key Methods:**
- `get_balance()`: Getter method providing controlled access to private balance
- `deposit(amount)`: Public method to modify private balance with validation
- `withdraw(amount)`: Public method to modify private balance with validation
- `get_transaction_count()`: Getter for protected attribute

**Usage:**
```python
account = BankAccount("ACC123", 1000)
print(account.account_number)  # Public - accessible
print(account.get_balance())    # Private - accessed via method
# print(account.__balance)      # This would cause AttributeError
account.deposit(500)
account.withdraw(200)
```

---

## 2. Inheritance (2.5 Marks)

### Description

Inheritance is a mechanism where a new class (child/subclass) is derived from an existing class (parent/superclass). The child class inherits all attributes and methods from the parent class and can also add new attributes/methods or override existing ones.

**Benefits:**
- Code reusability
- Avoids code duplication
- Establishes a relationship between classes
- Supports polymorphism

In Python, inheritance is achieved using: `class ChildClass(ParentClass):`

### Python Example

**Parent/Base Class:**
- `Animal`: Base class for all animals with common methods like `make_sound()`, `move()`, and `get_info()`

**Child Classes:**
- `Dog(Animal)`: Inherits from Animal, overrides `make_sound()`, adds `fetch()` method
- `Cat(Animal)`: Inherits from Animal, overrides `make_sound()`, adds `climb()` method

**Usage:**
```python
dog = Dog("Buddy", "Golden Retriever")
cat = Cat("Whiskers", "Orange")

print(dog.get_info())      # Inherited method
print(dog.make_sound())     # Overridden method
print(dog.fetch())          # Dog-specific method
print(dog.move())           # Inherited method
```

---

## 3. Polymorphism (2.5 Marks)

### Description

Polymorphism means "many forms". It allows objects of different classes to be treated as objects of a common base class. The same method call can behave differently depending on the object type.

In Python, polymorphism is achieved through:
- **Method overriding**: Same method name, different implementation
- **Duck typing**: "If it walks like a duck and quacks like a duck, it's a duck" - works with any object that has the required methods
- **Operator overloading**

**Benefits:**
- Code flexibility
- Easier to extend functionality
- More intuitive and readable code

### Python Example

**Example 1: Method Overriding**
```python
def animal_sounds(animals):
    for animal in animals:
        print(animal.make_sound())  # Same method call, different behaviors

animals = [
    Dog("Max", "Labrador"),
    Cat("Fluffy", "White"),
    Bird("Tweety")
]

animal_sounds(animals)  # Each animal makes its own sound
```

**Example 2: Duck Typing**
```python
class Car:
    def start(self):
        return "Car engine started: Vroom!"

class Motorcycle:
    def start(self):
        return "Motorcycle engine started: Brrrrm!"

def start_vehicle(vehicle):
    print(vehicle.start())  # Works with any object that has start() method

car = Car()
motorcycle = Motorcycle()
start_vehicle(car)        # Works
start_vehicle(motorcycle) # Works
```

---

## 4. Abstraction (2.5 Marks)

### Description

Abstraction is the process of hiding complex implementation details and showing only the essential features of an object. It focuses on what an object does rather than how it does it.

In Python, abstraction is achieved using:
- **Abstract Base Classes (ABC)**: From the `abc` module
- **Abstract methods**: Methods without implementation (must be implemented by subclasses)
- **Interfaces**: Contracts that classes must follow

**Benefits:**
- Simplifies complex systems
- Reduces complexity
- Focuses on essential features
- Ensures consistent interface

### Python Example

**Abstract Base Class:**
- `Shape(ABC)`: Abstract base class with abstract methods `calculate_area()` and `calculate_perimeter()`
- Cannot be instantiated directly - must be subclassed

**Concrete Classes:**
- `Rectangle(Shape)`: Implements `calculate_area()` and `calculate_perimeter()` for rectangles
- `Circle(Shape)`: Implements `calculate_area()` and `calculate_perimeter()` for circles
- `Triangle(Shape)`: Implements `calculate_area()` and `calculate_perimeter()` for triangles

**Usage:**
```python
shapes = [
    Rectangle(5, 3),
    Circle(4),
    Triangle(6, 4, 5, 5)
]

# Use abstraction - we don't need to know the implementation details
for shape in shapes:
    print(f"{shape.get_name()}")
    print(f"  Area: {shape.calculate_area():.2f}")
    print(f"  Perimeter: {shape.calculate_perimeter():.2f}")
```

**Note:** You cannot instantiate an abstract class directly:
```python
# shape = Shape("Generic")  # This would raise TypeError
```

---

## Summary of OOP Concepts

1. **Encapsulation**: Bundling data and methods, hiding implementation
2. **Inheritance**: Creating new classes from existing ones
3. **Polymorphism**: Same interface, different implementations
4. **Abstraction**: Hiding complexity, showing only essential features

---

**Note:** Late submissions will be marked out of 50%.
