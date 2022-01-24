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
    public static void main(String args[]) {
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
   public static void main(String args[])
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
   public static void main(String args[]) {
     int x = 7;
     int y = 3;
     System.out.println(!(x < 6 && y > 0));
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
# Comparing Numbers, Strings, and Objects
```
public class Main {
  public static void main(String args[]) {
        System.out.println(getPlayer2Move(4));
    }
  public static int getPlayer2Move(int round) {
    int result = 0;
    if (round % 3 == 0)
      result = 3;
    else if (round % 2 == 0)
      result = 2;
    else if (round % 1 == 0)
      result = 1;
    return result;
   }
}
```
```
class Teststringcomparison1{
 public static void main(String args[]) {
  
   String str1 = "Hello";
   String str2 = "Hello";
   String str3 = new String("Hello");
   String str4 = "Bye";

   System.out.println(str1.equals(str2));// true
   System.out.println(str1.equals(str3));// true
   System.out.println(str1.equals(str4));// false
   }
}
```
- These are some examples for how we can compare numbers, strings, and objects in java
- The first script originates from the answer to FRQ4 Part2a, and shows how we compare numbers
- Depending on what round the user sets, getPlayer2Move checks it using modulus and the == operator 
- The second script shows how we compare strings and objects using the .equals() method
Web API
**frontend**
```
public class recipeapi {
    // GET request, no parameters
    @GetMapping("/recipeapi")
    public String covid19(Model model) throws IOException, InterruptedException, ParseException {
        // https://rapidapi.com/spamakashrajtech/api/corona-virus-world-and-india-data/
        //rapidapi setup:
        HttpRequest request = HttpRequest.newBuilder()
                .uri(URI.create("https://edamam-recipe-search.p.rapidapi.com/search?q=chicken"))
                .header("x-rapidapi-host", "edamam-recipe-search.p.rapidapi.com")
                .header("x-rapidapi-key", "f128759824mshba003fd35249c3cp186f26jsnf2cc1c16cd0d")
                .method("GET", HttpRequest.BodyPublishers.noBody())
                .build();
        HttpResponse<String> response = HttpClient.newHttpClient().send(request, HttpResponse.BodyHandlers.ofString());
        System.out.println(response.body());

        //alternative #1: convert response.body() to java hash map
        var map = new ObjectMapper().readValue(response.body(), HashMap.class);

        //alternative #2: convert response.body() to JSON object
        Object obj = new JSONParser().parse(response.body());
        JSONObject jn = (JSONObject) obj;

        //pass stats to view
        //model.addAttribute("map", map);
        model.addAttribute("jn", jn);
        //model.addAttribute("timezone", map.get("timezone")  ); //illustrative of map get
        //model.addAttribute("timezone", jo.get("timezone"));  //illustrative of jo get


        return "recipeapi";
    }
}
```
**backend**
```
<div class="row justify-content-md-center">
            <h1 style="color: white"><center><strong>Cool Recipe Ideas by Edamam</strong></center></h1>
        </div>

        <table class="table" style="background-color: pink">
            <tr>
                <th>Dish</th>
                <th>Recipe</th>
                <th>Calories</th>
                <th>Weight</th>
                <th>Image</th>
            </tr>

            <tr th:each="hits : ${jn.hits}">
                <td th:text="${hits.recipe.label}"></td>
                <td th:text="${hits.recipe.shareAs}"></td>
                <td th:text="${hits.recipe.calories}"></td>
                <td th:text="${hits.recipe.totalWeight}"></td>
                <td th:text="${hits.recipe.image}"></td>
            </tr>
        </table>
```
![](https://github.com/yeonjoonhong/m22-p1-mortmons/blob/main/src/main/resources/static/images/Screenshot%202022-01-24%20083205.png)
- Passing the data from this food API from RapidAPI to JSON 
- Can then pass it over to HTML and call it in the table to format it 