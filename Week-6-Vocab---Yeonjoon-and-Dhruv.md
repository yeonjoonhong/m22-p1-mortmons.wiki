## # Tech Terms | CB FRQ

> Casting, specifically for Division - when dividing integers, we will change the data type (cast) to doubles or floats so we can get the true result of the division including decimal places rather than the truncated number int would return.
>- threshold = ((double) (total-(greatest+lowest)))/((double) itemsSold.length-2);

> **Casting,** specifically for Truncating or Rounding - By casting a double to an int we can truncate the number as casting it will directly remove all decimal places. If we want to round, we can first check to see if the first decimal place is greater than 5, or 4 (in which case repeat for second decimal place) and if it is, we can add one to the decimal value before truncating to round.
>- password += (int) (Math.random() *10);
<br />

> **Wrapper Classes**, why to wrap int, double - wrapper classes allow us to treat native data types as objects through classes which empowers us to use associated functions and methods of manipulation that only work with objects rather than simple data types which numbered many in this OOP language.

>- itemsSold[ii] += Integer.parseInt(itemsSoldString.split(",")[ii]);
<br />

> **Concatenation**, rules on mixed type Concatenation - to append one variable to another. Often we see this used to concatenate a string to a string or a character / numeric data type to a string. When concatenating two vars, the second variable is always changed to the type of the first variable listed.
>- option1 = "Thanks for attending. You will be served " + options[selection-1] + ".";
<br />

> **Math** class, specifically Random usage - Random returns a (nearly) random double between 0 and 0.999... It can be used to get a random input for anything by multiplying its output to match your desired inputs and then adding one, for example if we multiply by 10, we get values from 0 to 9.999.... and then we can add one and cast to an int to get values from 1 to 10.
>- password += (int) (Math.random() *10);
<br />

> **Compound Boolean Expression** - these are expressions of multiple booleans that evaluate to a single boolean, often used in if statements. There are three logic operators mainly used in these expressions, ! is NOT, && is AND, || is OR. Through a combination of these and () we can get our desired formula for a single boolean output.
>- if (selection < 4 && selection > 0) {output = (options[selection-1]);} else {output = ("fish");} 

> Truth Tables - table format to express boolean outputs ( T or F ) to see if every logical operation on them will return a desired value. It will often list all potential combos of input boolean T/F values and the outputs from operators like AND, OR, NOR, NAND, XOR, XAND, XNOR, etc.
> 1 is treated as true while 0 is treated as false
 
| A | B | AND | OR | XOR | XAND |
| ---- | ---- | -- | -- | -- | --  |
| true | true | true | true | false | true |
| true | false | false | true | true | false |
| false | true | false | true | true | false |
| false | false | false | false | false | true |

> Uses: used in for loops, while loops, boolean expressions, etc.

> **De Morgan's Law** - The opposite of two booleans is the opposite of the booleans together. 
>- !(a && b) = !a || !b , !(a || b) = !a AND !b

> Comparing Numbers 
>- "==" for comparing values
>- "="  for comparing variables
>- "!=" for does not equal
>- "<" and ">" for less than and greater than
>- "<=" and ">=" for less than (or equal to) and greater than (or equal to)

> Comparing Strings  
>- str1.equals(str2)

> Comparing Objects 
>- a.equals(b) 
>- a.compareTo(b) or compare(a, b) -- compares 2 Strings, returns 0 if they are equal

> Example:
>- if (wage == 0 || wage < lowest)

<br />

> For loop
>- for (int i = lowerBound; i < upperBound; i += increment)

> Enhanced For Loop - iterates through elements in an array or list
>- for (int i=0; i < emoloyeeCount; i++) {
    itemsSold[i] += Integer.parseInt(itemsSoldString.split(",")[i]);
}

> While loop
>- while (currentRound <= maxRounds && player1Coins > 3 && player2Coins > 3) {
    player1Coins -= 2;
    player2Coins -= a(currentRound);
    currentRound++; 
}

> **Do while** loops are while loops, that unlike normal while loops "do" the code and then check the conditions while while loops check the condition before and if true, then run the code within
>- int i = 0; do{ ~code~ i--; } while(i > 0);

> Nested for loops - when you have one for loops "nested" or inside the first for loop. Helps iterate through a list or array and compares the values
>- for (int x = 0; x < width; x++) {
    for (int y = 0; y < height; y++) {
<br />

> Big O notation (Hash map, Binary Search, Single loop, Nested Loop) - If your code runs once regardless of input its O(1), if it runs the same number of times as the input, such as printing the elements of an array then O(n), if nested loop then O(n^2). 
>- designed to reduce runtime
>- in methods like Binary Search, java finds an item from a sorted list (has to be sorted). Consistently halves the interval in which the desired number (thing searched for) until it gets to the number. In large (10^n) arrays, it's useful to use binary search instead of iterating through every number
<br />

> Creating a Class, Describe Naming Conventions 
>- public class Unit6Frq1
>- for naming classes, you want to use uppercase for the first letter of each word 
>- for naming methods, you want to uppercase the first letter of each word AFTER the first word
<br />

> Constructor, describe why there is no return - constructor is method in java that initializes an object before it can be called to be used
>- it is used to call other methods, print things to stdout, initialize variables, etc.

```
public class Unit2Frq1 {
    private String gradShow;
    private String funVariable;
        public Unit2Frq1(String gradShow) {
            this.gradShow = gradShow;
        }
        public Unit2Frq1(String gradShow, String funVariable) {
            this.gradShow = gradShow;
            this.funVariable = funVariable;
        }
}
```
> Accessor Methods - "get methods" or getters, a method that can be used by any class to access the private attributes/field of another class. These are known as getters (they get a value).
```
public String getGradShow() {
    return(gradShow);
}
```

> Mutator Methods - "set methods" or setters, 
>- a mutator method is a way of changing the value of an attribute (private variable). This allows other classes to update attributes of a different class without truly having access to the private variable. Mutators are also known as setters, because they set a value for an attribute. Setters should be void return type, meaning that the method does not return any object, because their purpose is only to change the value of an attribute.

```
public void setGradShow(String gradShow) {
    this.gradShow = gradShow;
}
```

<br />

> Static variables, Class variables - static is defined and set in the class itself rather than in an instance of the class. We can use this to save memory, save time, and have variables that are consistent across all instances (variables defined in class outside of method) of a particular class. AVailable to all methods

```
private static String hostName;
private static String address;
```

> Static methods, Class methods - methods that are accessible (can be called and uses) throughout a class, can extend beyond a class. They can be called without creating an object of that class
```
class Unit5Frq1 {
    public static String invite(String person, String address, String hostName) {
        return "Dear " + person + ", please attend my event at " + address + ". See you then, " + hostName + ".";
    }
```
```
Unit5Frq1.invite("Mr. Mortenson");
```
<br />

> Keyword this
>- the this keyword is used to refer to instance variables (attributes) instead of method variables. Used to refer to current object in a method or constructor to eliminate confusion between an attribute and a parameter.
```
public String pwFunction(){
    return "Your password is " + this.pwGen() + ", and a total of " + this.pwCount() + "passwords have been generated";
}

```

> Main Method, tester methods
>- the method that is run first; It is used to call classes and methods within them to test different things or return a value to stdout.

```
public static void main(String[] args) {
   
}
```

> Inheritance, extends: inheritance is a system of classes (superclass and subclasses) in which the superclass acts as a parent class. The superclass cannot create objects, but it has abstract methods defined in the subclasses.

```
class Superclass {
    . . . .
    . . . .
}

class Subclass extends Superclass {
    . . . .
    . . . .
}
```

> Subclass constructor, super Keyword: a Subclass is constructed like so: public class Subclass extends SuperClass. The Super keyword is used to refer to a parent class, which can be extended into Subclasses.

<br />

> Overloading a method, same name different parameters:
>- Overloading happens when you have two methods with the same name but different signatures (or arguments). In a class we can implement two or more methods with the same name. Overloaded methods are differentiated based on the number and type of parameter passed as arguments to the methods.
>- Mainly used to set up different syntaxes for a function. 

```
class Unit2Frq1 {
    private String gradShow;
    private String funVariable;

    public Unit2Frq1(String gradShow) {
        this.gradShow = gradShow;
    }
    public Unit2Frq1(String gradShow, String funVariable) {
        this.gradShow = gradShow;
        this.funVariable = funVariable;
    }
}
```

> Overriding a method, same signature of a method - when a method is overridden, the parent and child classes both contain the same method. The method is defined in the parent class, but a different definition is added to the child class.

```
abstract class _ePowers {
    protected abstract void init();
}

class eFor extends _ePowers {
    @Override
    protected void init() {
        super.setStartTime();
        super.name = "For";
        int limit = super.size;
        double[] eForArray = new double[limit];
        eForArray[0] = (double) 1.0;
        for (int ii=1;ii<limit;ii++) {
            eForArray[ii] = (double) Math.exp(1.0) * eForArray[ii-1];
        }
    }
}
```
> Abstract Class, Abstract Method: An abstract class is a parent class which is extended into subclasses. Also, an abstract class isn’t used to create objects, but rather to create other classes. Abstract methods are methods which are defined in child classes, but used by the parent class.
<br />

> Object superclass methods: toString(), compare(), clone()
>- Every class written consists methods of Object
>- toString() - Returns a string representation of object
>- compare() - Compares two objects and returns a numerical value.
>- clone() - Creates and returns a copy of specified object

> Late binding of object, referencing superclass object, ie Animal a = new Chicken(); Animal b = new Goat();: A superclass is used to create objects of different subclasses.

> Polymorphism: any of overloading, overriding, late binding: polymorphism is when multiple subclasses and superclasses are related to each other and thus share attributes/methods.






