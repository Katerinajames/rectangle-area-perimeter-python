# Rectangle Class

A simple Python class that represents a rectangle and provides methods to calculate its area and perimeter.

## Features

- Initialize a rectangle with width and length
- Calculate the area of the rectangle
- Calculate the perimeter of the rectangle

## Usage

```python
from rectangle import Rectangle   # if saved in a separate file
# Create a rectangle with width = 2 and length = 3
rect = Rectangle(2, 3)

print(rect.area())       # Output: 6
print(rect.perimeter())  # Output: 10

# Create another rectangle (1x1)
square = Rectangle(1, 1)

print(square.area())       # Output: 1
print(square.perimeter())  # Output: 4


Class Methods
Method	Description	Formula
area()	Returns the area of the rectangle	width × length
perimeter()	Returns the perimeter of the rectangle	2 × (width + length)
Example Output

---------------------
6
10
1
4

Requirements

    Python 3.x
