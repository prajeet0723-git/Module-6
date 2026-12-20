## PRAJEET M (26017091)

# 1. Python OOP: Abstract Class & Method Example

## 🎯 AIM

To create an **abstract class** named `Shape` with an **abstract method** `calculate_area`, and implement this method in two subclasses: `Rectangle` and `Circle`.

---

## 🧠 ALGORITHM

1. **Import ABC module**:
   - Use `from abc import ABC, abstractmethod` to define abstract classes and methods.

2. **Create Abstract Class `Shape`**:
   - Define an abstract method `calculate_area()` with `@abstractmethod`.

3. **Create Subclass `Rectangle`**:
   - Set default values for `length` and `breadth`.
   - Override `calculate_area()` to compute the rectangle area.

4. **Create Subclass `Circle`**:
   - Set default value for `radius`.
   - Override `calculate_area()` to compute the circle area.

5. **Create Objects & Call Methods**:
   - Instantiate `Rectangle` and `Circle`.
   - Call their `calculate_area()` methods.

---

## 💻 Program
```py
from abc import ABC, abstractmethod
import math

class Shape(ABC):
    @abstractmethod
    def calculate_area(self):
        pass

class Rectangle(Shape):
    length = 5
    breadth = 3

    def calculate_area(self):
        return self.length * self.breadth

class Circle(Shape):
    radius = 4

    def calculate_area(self):
        return round(math.pi * self.radius * self.radius, 2)

rect = Rectangle()
circ = Circle()
print("Area of Rectangle:", rect.calculate_area())
print("Area of Circle:", circ.calculate_area())
```

## Output
<img width="792" height="914" alt="Python OOP: Abstract Class & Method Example Output" src="./images/01_abstraction_shape.png" />

## Result
Successfully wrote a Python program demonstrating abstraction using an abstract base class `Shape` and its subclasses `Rectangle` and `Circle`.

# 2. Python OOP: Encapsulation with Private Members

## 🎯 AIM

To implement **Encapsulation** in Python by defining a class `Rectangle` with **private member variables** `__length` and `__breadth`.

---

## 🧠 ALGORITHM

1. **Define the Class**:
   - Create a class `Rectangle` with two private attributes: `__length` and `__breadth`.

2. **Initialize Variables**:
   - Use the `__init__()` constructor to set initial values for `__length` and `__breadth`.

3. **Print Values**:
   - Display the private variables from within the class to demonstrate access.

4. **Instantiate the Object**:
   - Create an object of the `Rectangle` class to trigger the constructor.

---

## 💻 Program
```py
class Rectangle:
    __length = 0
    __breadth = 0

    def __init__(self):
        self.__length = 5
        self.__breadth = 3
        print("Length:", self.__length)
        print("Breadth:", self.__breadth)

rect = Rectangle()
```

## Output
<img width="575" height="522" alt="Python OOP: Encapsulation with Private Members Output" src="./images/02_encapsulation_rect.png" />

## Result
Successfully wrote a Python program demonstrating encapsulation with private member variables `__length` and `__breadth` inside the `Rectangle` class.

# 3. Method Overriding-Fish and Shark Class Inheritance in Python

## 🧠 AIM:
To write a Python program that demonstrates class inheritance by creating a parent class `Fish` with a method `type`, and a child class `Shark` that overrides the `type` method.

## 📋 ALGORITHM:

1. Define the `Fish` class with a method named `type()` that prints `"fish"`.
2. Define the `Shark` class as a subclass of `Fish`, and override the `type()` method to print `"shark"`.
3. Create an instance of the `Fish` class named `obj_goldfish`.
4. Create an instance of the `Shark` class named `obj_hammerhead`.
5. Use a `for` loop to iterate over both objects.
6. Within the loop, call the `type()` method using the loop variable.
7. Output will demonstrate method overriding: printing `"fish"` and `"shark"` accordingly.

## 💻 PROGRAM:
```py
class Fish:
    def type(self):
        print("fish")

class Shark(Fish):
    def type(self):
        print("shark")

obj_goldfish = Fish()
obj_hammerhead = Shark()

for sea_creature in (obj_goldfish, obj_hammerhead):
    sea_creature.type()
```

## OUTPUT
<img width="689" height="578" alt="Method Overriding - Fish and Shark Class Inheritance in Python Output" src="./images/03_method_overriding.png" />

## RESULT
Successfully wrote a Python program demonstrating method overriding with the `Fish` parent class and `Shark` child class.

# 4. Python OOP: Operator Overloading (Less Than `<`)

## 🎯 AIM

To write a Python program that demonstrates **operator overloading** by overloading the **less than (`<`)** operator using a custom class.

---

## 🧠 ALGORITHM

1. **Create Class `A`**:
   - Define the `__init__()` method to initialize the object with a value `a`.

2. **Overload the `<` Operator**:
   - Define the `__lt__()` method with logic:
     - If `self.a < o.a`, return `"ob1 is less than ob2"`
     - Else, return `"ob2 is less than ob1"`

3. **Create Objects**:
   - Instantiate two objects `ob1` and `ob2` with values.

4. **Use `<` Operator**:
   - Use `print(ob1 < ob2)` to trigger the overloaded behavior.

---

## 💻 Program
```py
class A:
    def __init__(self, a):
        self.a = a

    def __lt__(self, o):
        if self.a < o.a:
            return "ob1 is less than ob2"
        else:
            return "ob2 is less than ob1"

ob1 = A(2)
ob2 = A(3)
print(ob1 < ob2)
```

## Output
<img width="575" height="552" alt="Python OOP: Operator Overloading (Less Than `<`) Output" src="./images/04_operator_overloading.png" />

## Result
Successfully wrote a Python program demonstrating operator overloading by defining the `__lt__` method for the `<` operator.

# 5. Python OOP: Polymorphism with Classes

## 🎯 AIM

To create two specific classes — `Beans` and `Mango`. Then, create a **generic function** that can accept any object and determine its **type** (Fruit or Vegetable) and **color**, using polymorphism.

---

## 🧠 ALGORITHM

1. **Create Class `Beans`**:
   - Define `type()` method that prints `"Vegetable"`.
   - Define `color()` method that prints `"Green"`.

2. **Create Class `Mango`**:
   - Define `type()` method that prints `"Fruit"`.
   - Define `color()` method that prints `"Yellow"`.

3. **Define Generic Function `func(obj)`**:
   - Call `obj.type()` and `obj.color()` — this works with both `Beans` and `Mango` objects, showcasing **polymorphism**.

4. **Create Objects**:
   - Instantiate `Beans` and `Mango`.
   - Pass them to `func()` and execute the program.

---

## 💻 Program
```py
class Beans:
    def type(self):
        print("Vegetable")

    def color(self):
        print("Green")

class Mango:
    def type(self):
        print("Fruit")

    def color(self):
        print("Yellow")

def func(obj):
    obj.type()
    obj.color()

obj_beans = Beans()
obj_mango = Mango()
func(obj_beans)
func(obj_mango)
```

## Output
<img width="468" height="882" alt="Python OOP: Polymorphism with Classes Output" src="./images/05_polymorphism_classes.png" />

## Result
Successfully wrote a Python program demonstrating polymorphism using the `Beans` and `Mango` classes with a generic `func()` function.
