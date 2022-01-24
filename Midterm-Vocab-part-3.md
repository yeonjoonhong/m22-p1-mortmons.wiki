- this Keyword

```
import java.lang.Math;

public class Program {
    public static void main(String[] args) {
        double test1 = 1.234;
        double test2 = -1.567;
        
        // Math.round may go towards negative or positive infinity.
        System.out.println(Math.round(test1));
        System.out.println(Math.round(test2));
        
        // Casting to int will remove the fractional part.
        // This truncates the number.
        System.out.println((int) test1);
        System.out.println((int) test2);
   }
} 
```

- main method, tester methods

```
package myjavacode;

public class MyClass {

    public static void main(String[] args) {

    }
}
```

- Inheritance, extends

```
class Super {
   .....
   .....
}
class Sub extends Super {
   .....
   .....
}
```

- Subclass constructor, super Keyword

```
public class Subclass extends Superclass {

    // overrides printMethod in Superclass
    public void printMethod() {
        super.printMethod();
        System.out.println("Printed in Subclass");
    }
    public static void main(String[] args) {
        Subclass s = new Subclass();
        s.printMethod();    
    }
}
```

- Overloading a method, same name different parameters

```
public class Area {
    public double area(double s) {
        double area = s * s;
        return area;
    }

    public double area(double l, double b) {
        double area = l * b;
        return area;
    }
}
```

- Overriding a method, same signature of a method

```
// Inherited class
class Child extends Parent {
    // This method overrides show() of Parent
    @Override
    void show()
    {
        System.out.println("Child's show()");
    }
}
```  

- Abstract Class, Abstract Method

```
// Abstract class
abstract class Animal {
  // Abstract method (does not have a body)
  public abstract void animalSound();
  // Regular method
  public void sleep() {
    System.out.println("Zzz");
  }
}

// Subclass (inherit from Animal)
class Pig extends Animal {
  public void animalSound() {
    // The body of animalSound() is provided here
    System.out.println("The pig says: wee wee");
  }
}

class Main {
  public static void main(String[] args) {
    Pig myPig = new Pig(); // Create a Pig object
    myPig.animalSound();
    myPig.sleep();
  }
}
```

- Object superclass methods: toString(), compare(), clone()

```
public String toString() {
```

- Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();

An object is late bound when it is assigned to a variable declared to be of type Object.
Objects of this type can hold references to any object, but lack many of the advantages of early-bound objects

- Polymorphism: any of overloading, overriding, late binding

```
import java.util.ArrayList;
import java.util.List;

abstract class Pet{
    public abstract void makeSound();
}

class Cat extends Pet{

    @Override
    public void makeSound() {
        System.out.println("Meow");
    }  
}

class Dog extends Pet{

    @Override
    public void makeSound() {
        System.out.println("Woof");
    }
 
}
```