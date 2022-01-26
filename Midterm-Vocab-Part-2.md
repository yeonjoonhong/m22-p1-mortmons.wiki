### for loop, enhanced for loop
```
for (int i = 0; i <= 10; i = i + 2) {
  System.out.println(i);
}
   }
```

- decrementing until value is reached that discontinues loop


#### Normal loop vs Enhanced for loop

```
for (int i = 0; i < myArray.length; i++) {
    System.out.println(myArray[i]);
}
```

```
for (int myValue : myArray) {
    System.out.println(myValue);
}
```

- the colon represents the word "in"
- the enhanced for loop can help print the elements of an array

![](https://1.bp.blogspot.com/-sbcx1gZN5Zs/XPeFw4TNCdI/AAAAAAAAU9A/d37MRLD2RsMX7DyiFc9DglQn27VtAvVZACLcBGAs/w1200-h630-p-k-no-nu/The%2BEnhanced%2Bfor%2Bloop%2Bin%2BJava%2B-%2BHostmann%2Bbook.png)


### while loop versus do while loop (change)


#### While Loop
```
int i = 0;
while (i < 5) {
  System.out.println(i);
  i++;
}
```



#### While DO LOOP 
```
int counter = 0;
do { 
     system.out.println("I will print");
   } while (counter > 0);
```

- if conditiion is not true, will go on, if condition is true will repeat until condition is not true
- while do loop will print once then stop, whereas a while loop will not print at all. 


### nested loops (change)
```
for (int i = 0; i < 3: i+++) {
       for (int j = 0; j < 2; j+++)
       system.out.println(i + " " + j):

       system.out.println();
}
```

![](https://runestone.academy/ns/books/published//csawesome/_images/nestedloops.png)

- two different loops for two different conditions, each loop will repeat until increment/decrement and then finish with end statement then continue



### Big O notation (Hash map, Binary Search, Single loop, Nested Loop)

#### Hash Map Example

```
const smallCollection = [1, 2, 3, 4];
const gigantCollection = [1, 2, 3, ...., 10000];

function findFirstIndex(n) {
    const firstIndex = n[0];

    return firstIndex;
}
```

- in terms of time, describes the upper bound it takes a function to execute. Referred to as worst-case scenario since it is the greatest value of time
- how much memory is used by the algorithim

for a hash map, they would use O(1), which implies it takes a constant amount of time to run program

- O(n) implies the rate at time it takes to run a function is linear






### Creating a Class, describe Naming Conventions
```
class Teacher {
    int id;
    String name;
    String address;
    String phone;
    Teacher(int id, String name, String address, String phone)   (
        this.id = id;
        this.name = name;
        this.address = address;
        this.phone = phone;
    )
)

class Student extends Teacher(
    Student() ( 
       super(01, "Ahmad", "Kabul", "07830482");
    )
)
```

![](https://i.ytimg.com/vi/XXXs6MbnFYY/maxresdefault.jpg)
- the naming conventions should be nouns that hint at the objective of what the code is trying to achieve 



### Constructor, describe why there is no return

```
// Create a Main class
public class Main {
  int x;  // Create a class attribute

  // Create a class constructor for the Main class
  public Main() {
    x = 5;  // Set the initial value for the class attribute x
  }

  public static void main(String[] args) {
    Main myObj = new Main(); // Create an object of class Main (This will call the constructor)
    System.out.println(myObj.x); // Print the value of x
  }
}

// Outputs 5
```

our constructor is "MyClass obj = new MyClass();"
creating an object of the. class to retain for later

- because it is not called directly by code. Instead by memory allocaton. 


### Accessor methods, relationship to getter

```
public class Linked list
{
    protected Element head;
    protected Element tail;

    public Element getHead ()
      { return head; }

    public Element getTail ()
      { return tail; }

    public boolean inEmpty ()
      { return head == null, }

}
```

getter is an accessor method that allows a way to access a value of a variable outside the class

### Mutator methods, relationship to setter, describe void return type

```
public void setFirstName(String mr)
{
    firstName=mr;
}
public void setLastName(String mort) 
{
    lastName-mort;
}
public void setSocialSecurity(int 503940)
{
    socialsecurity=503940;
}


- relationship to setter is that the setter establishes/updates the value and the mutator is similar to setter in the sense that it is updating the value

- enables you to change the values of the variable inside the class. There is no return type since it is modifying the value. 
```

### Static variables, Class variables
```
public class Static_Block {

    static String str = " ";
    static 
    {
       system.out.println("I am first executing...");
       str = "Hello";
    }
    public static void main (String args[])
    {
       system.out.println("I am in Main now...");
       system.out.println("The value of the str is : " str + "world");
    }
}
```
 

- values that aren't going to change within a class, for instance-- the same company for a bunch of people. The name of the company is a static variable for everyone. Data I don't need to duplicate across and can instead leave as fixed. 


### Static methods, Class methods
```
class Shape {
    
   static count = 0

   constructor(sides) {
    thils.sides = sides; 
    Shape.count += 1;
   }
 
   static numShapes() {
    return Shape.count;
   }
 }

  let triangle = new Shape(3);
  let square = new Shape(4); 
  console.log(Shape.numShapes());
```


 - utility functions that are simplistic and not dynamic. Common to create/clone objects. 