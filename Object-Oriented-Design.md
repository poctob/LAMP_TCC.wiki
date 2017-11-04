## Object Oriented Design Principles

[http://valuebound.com/resources/blog/object-oriented-programming-concepts-php-part-1](http://valuebound.com/resources/blog/object-oriented-programming-concepts-php-part-1)

[https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design](https://scotch.io/bar-talk/s-o-l-i-d-the-first-five-principles-of-object-oriented-design)

* Class 
* Objects
* Inheritance
* Interface
* Abstraction
* Magic Methods
    
## Classes and Objects
Class is a programmer-defined data type, which includes local methods and local variables.
Class is a collection of objects. Object has properties and behavior.

```
<?php
//class definition
class Dog {
    private $name;
    public function getName() {
      return $this->name;
    }
}
//class object instantiation
$dog = new Dog();
echo $dog->getName();
 ?>
```

* Single Responsibility
A class should have one and only one reason to change, meaning that a class should have only one job.
Example 1:
```
<?php
//Single responsibility
class Dog {
    private $name;
    public function getName() {
      return $this->name;
    }

    public function sleep($howLong) {
    }

    public function play($toy) {
    }
}
//class object instantiation
$dog = new Dog();
echo $dog->play('ball');
 ?>
```
Example 2, what's wrong with this class?:

```
<?php

class Dog {
    private $name;
    private $food;

    public function getName() {
      return $this->name;
    }

    public function addFood($howMuch) {
    }

}

$dog = new Dog();
echo $dog->addFood(10);
 ?>
```

* Open Closed
Classes should be open for extension, but closed for modification.

```
<?php

class Dog {

    public function play($toy) {
       echo 'Woof, woof';
    }
}

class LazyDog extends Dog {

    public function play($toy) {
       echo '...';
       $this->sleep(10);
    }

    public function sleep($howLong) {
       echo 'Zzzzz';
    }
}

$dog = new LazyDog();
echo $dog->play('ball');
 ?>
```

* Encapsulation and Information Hiding
[https://en.wikipedia.org/wiki/Encapsulation_(computer_programming)](https://en.wikipedia.org/wiki/Encapsulation_(computer_programming))

## Inheritance

* Liskov Substitution
Every subclass/derived class can be substituted for their base/parent class.

* Single Level and Multilevel Inheritance

* Trait Classes and Multiple Inheritance
[http://php.net/manual/en/language.oop5.traits.php](http://php.net/manual/en/language.oop5.traits.php)

## Interfaces
* Interface segregation
A client should never be forced to implement an interface that it doesn't use or clients shouldn't be forced to depend on methods they do not use.

## Abstract Classes
* Dependency inversion
Entities must depend on abstractions not on concretions. It states that the high level module must not depend on the low level module, but they should depend on abstractions.
