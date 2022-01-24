# Casting, specifically for Division
```
return (total - min - max) / (double) (itemsSold.length - 2)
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
        
        // ... Math.floor will always go towards negative infinity.
        System.out.println(Math.floor(test1));
        System.out.println(Math.floor(test2));
        
        // ... Math.round may go towards negative or positive infinity.
        System.out.println(Math.round(test1));
        System.out.println(Math.round(test2));
        
        // ... Casting to int will remove the fractional part.
        // This truncates the number.
        System.out.println((int) test1);
        System.out.println((int) test2);
```
**Output**
```
1.0
-2.0
1
-2
1
-1
```
-
# Wrapper Classes, why wrap int, double
```

```
-
# Concatenation, rules on mixed type Concatenation
```

```
-
# Math class, specifically Random usage
```

```
-
# Compound Boolean Expression
```

```
-
# Truth Tables
```

```
-
# De Morgan's Law
```

```
-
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