## Review

1. How do create a constant variable within PHP class?
2. How do you access a constant variable from within PHP class?
3. How do you access a constant variable from outside of PHP class?
4. Explain the purpose of the key word `static`.
5. How do you access static functions and variables from within the class?
6. How do you access static functions and variables from outside the class?
7. What is the key word `self`?
8. How do you extend a class in PHP?
9. How do you call parent class constructor in PHP?
10. What is the key word `parent`?

## Exercise
Refactor the cat feeder program as follows:
Create a single Feeder class, this class shall have a member variable `portionSizes` which should contain an array of all possible portion sizes for a feeder. Add an accessor for `portionSizes`.
Feeder class shall have a member variable `foodBinCapacity` which should storage contain capacity of the food bin. Add an accessor for `foodBinCapacity`.
Extend the Feeder class with two classes CatFeeder and DogFeeder.
CatFeeder portion sizes shall be 1, 2, and 3 ounces, the food bin capacity shall be 50 ounces.
DogFeeder portion sizes shall be 2,4,8 and 10 ounces, the food bin capacity shall be 100 ounces.

Don't forget to update your functions to account for new member variables.

Test you classes by calling `emptyFeeder` function.
