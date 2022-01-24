# Casting, specifically for Division
```
return (total - min - max) / (double) (itemsSold.length - 2);
```
- casting, more specifically type-casting, is the method of assigning one primitive data type to another
- this code is from FRQ 6 and it involves using the primitive data type double 
- we want to cast this 'itemsSold.length - 2' to double, giving a floating point result 
- can be thought of as casting a clay pot(changing the variable to what we desire)\
[source](https://runestone.academy/ns/books/published//apcsareview/VariableBasics/casting.html)
# Casting, specifically for Truncating or Rounding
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
**Output**
```
1
-2
1
-1
```
- This is an example of casting being used to change the primitive type of double to int
- Can use different methods like Math.random or simply int, though getting different results 
# Wrapper Classes, why wrap int, double
```
public class Test { 

   public static void main(String args[]) {
      int x = Integer.parseInt("9");
      double c = Double.parseDouble("5");

      System.out.println(x);
      System.out.println(c);
   }
}
```
**Output**
```
9
5.0
```
- wrapper classes let us use primitive data types as objects 
- this specific example shows the usage of wrapper class Integer with parseInt() Method that lets us change string to integer  
# Concatenation, rules on mixed type Concatenation
```
System.out.println("Your new sequence is " + gradShow);
```
- concatenation allows us to combine strings together to make a longer string 
- this is an example from FRQ2 where we used '+' to add 'private String gradShow' to a string 
# Math class, specifically Random usage
```
public class Random {
  
    // driver code
    public static void main(String args[]) {
        // define the range
        int max = 10;
        int min = 1;
        int range = max - min + 1;
  
        // generate random numbers within 1 to 10
        for (int i = 0; i < 10; i++) {
            int rand = (int)(Math.random() * range) + min;
  
            // Output is different everytime this code is executed
            System.out.println(rand);
        }
    }
}
```
**Output**
```
3
5
10
4
8
6
```
- The Math.random() method returns a random number between 0.0 and 1.0 
- This code works by using the method in a for loop that returns a different number between the set range every run
# Compound Boolean Expression
```
public class Test1
{
   public static void main(String[] args)
   {
     boolean cleanedRoom = true;
     boolean didHomework = false;
     if (cleanedRoom && didHomework)
     {
         System.out.println("You can go out");
     }
     else
     {
         System.out.println("No, you can't go out");
     }
   }
}
```
- Here is an example of a compound boolean expression using And(&&)
- Both cleanedRoom and didHomework must be true to get the "You can go out" message
- There is also the Or(||) and Not(!) equivalents to And(&&)
# Truth Tables
![](https://github.com/yeonjoonhong/m22-p1-mortmons/blob/main/src/main/resources/static/images/truthtable.jpg)
- This is a truth table that gives different scenarios with A and B as the boolean variables 
- This is just a way of visualizing compound boolean expressions in a neat way 
# De Morgan's Law
```
public class Test1
{
   public static void main(String[] args)
   {
     int x = 4;
     int y = 3;
     System.out.println(!(x < 3 && y > 2));
   }
}
```
**Output**
```
true
```
- De Morgan's Law is an extension of compound boolean expressions, allowing the use of various combinations
- In this example we see that if x is less than 3 and y greater than 2 then the output will be false 
- This is due to the use of Not(!) that essentially reverses the boolean output of what is in the parentheses
# Comparing Numbers
```

```
-
# Comparing Strings
```

```
-
# Comparing Objects
```

```
-