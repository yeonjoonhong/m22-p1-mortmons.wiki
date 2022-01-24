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
- Abstract Class, Abstract Method
- Object superclass methods: toString(), compare(), clone()
- Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();
- Polymorphism: any of overloading, overriding, late binding