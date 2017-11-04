## Object Oriented Design Principles

[http://valuebound.com/resources/blog/object-oriented-programming-concepts-php-part-1](http://valuebound.com/resources/blog/object-oriented-programming-concepts-php-part-1)

* Class 
* Objects
* Inheritance
* Interface
* Abstraction
* Magic Methods
    
## Classes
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

* Single resposibility
* Open closed
* Liskov substitution
* Interface segregatiom
* Dependency inversion
