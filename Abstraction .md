# 🐍 Python OOP: Abstract Class & Method Example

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
