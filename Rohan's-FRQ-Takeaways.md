# FRQ 2
```java
public class frq2{
// attributes not shown
private String oldSeq;
private String gradShow;

public frq2(String seq){  
  oldSeq = seq;
}

public String insertSegment(String segment, int ind){
  int IndexOF = oldSeq.indexOf(segment);
  String newSeq = oldSeq.substring(0, IndexOF) + oldSeq.substring(IndexOF + segment.length());
  System.out.println(newSeq);
  return newSeq;  
  }

public void changeSequence(String sequ){  
  gradShow = sequ;
  System.out.println("Your new sequence is " + gradShow);
}

public void display(){ 
  System.out.println(gradShow);
}
}
```
- This FRQ taught me the basics of utilizing and manipulating strings in java
- I had to figure out how to insert strings at certain indexes of other strings 
- Used concatenation in order to add strings together into a sentence 
- Also learned the basics of classes and private variables and setting arguments in methods 

# FRQ 3
```java
public class frq3{
  public String option1;

  public void attending(boolean rsvp){
    if(rsvp){
      System.out.println("attending");
    }
    else {
      System.out.println("not attending");
      System.exit(0);
    }
  }
  public void meal(int selection){
      if(selection == 1){
        option1 = "Thanks for attending. You will be served beef.";
      }
      else if(selection == 2){
        option1 = "Thanks for attending. You will be served chicken.";
      }
      else if(selection == 3){
        option1 = "Thanks for attending. You will be served pasta.";
      }
      else{
        option1 = "Thanks for attending. You will be served fish.";
      }
      System.out.println(option1);
    }
  }
```
- Learned how to use if/else/else if statements in order to determine output 
- Also using concatenation similar to unit2, but this time with other primitives like integers
- Practiced comparing integers using == operator 

# FRQ 4
## Part 1
```java
public class frq4p1{
  public static String longestStreak(String str){
    char previousChar = ' ';
    String largestStreak = "", currentStreak = "";
    for (int i = 0; i < str.length(); i++){
        if (str.charAt(i) != previousChar){
            currentStreak = "";
        }
        currentStreak += str.charAt(i);
        if (currentStreak.length() > largestStreak.length()){
            largestStreak = currentStreak;
        }
        previousChar = str.charAt(i);
        }
        return (largestStreak.charAt(0)+" "+largestStreak.length());
    } 
}
```
## Part 2
```java
import java.util.Random;
public class frq4p2 {
  private int maxRounds;
  public frq4p2(int s, int r){
    maxRounds = r;
  }
  public int getPlayer1Move(int round){
    Random random = new Random();
    int max=3, min=1;
    return random.nextInt(max - min + 1) + min;
  }
public int getPlayer2Move(int round) {
    int result;
    if (round % 3 == 0) {
        result = 3;
    } else if (round % 2 == 0) {
        result = 2;
    } else {
        result = 1;
    }
    return result;
}
public void playGame(){
    int round = 0;
    while(round < maxRounds) {
        round++;
        int player1Spending = getPlayer1Move(round);
        int player2Spending = getPlayer2Move(round);
    if(player1Spending > player2Spending) {
        System.out.println("PLayer 1 Wins");
    } else if(player1Spending < player2Spending) {
        System.out.println("PLayer 2 Wins");
    } else {
        System.out.println("Tie Game");
    }
  }
}
}
```
- This frq helped me consolidate my newfound knowledge regarding for loops 
- The if statements and comparisons using < and > operators allowed me to do tests 
- Part 2 is where I started to use multiple operators, and casting when comparing 
- Also started using while loops to iterate through multiple games 

# FRQ 5
## Part 1
```java
public class frq5p1 {
    private String hostName;

    private String address;

    public frq5p1(String n, String a)
    {
        hostName = n;
        address = a;
    }

    public String getHostName(){
        return hostName;
    }  

    public String whoInvited(String personInvited){
        String personInvited1 = personInvited;
        String greeting = "You are invited to my party, " + personInvited1 + ". It will be at " + address + ". From " + hostName;
        System.out.println(greeting);
        return greeting;
    }
}
```
## Part 2
```java
import java.util.Random;

public class frq5p2 {
    private static Random random = new Random();
    private String prefix;
    private static int passwordsGenerated =0;
    private int length;

    public frq5p2(int length,String prefix) {
        this.prefix = prefix;
        this.length = length;

    }
    public frq5p2(int length) {
        this.prefix = "A";
        this.length = length;
    }

    public String pwGen(){
        String pwd= this.prefix+".";
        for(int i=1;i<=this.length;i++){
            pwd+=random.nextInt(10);
        }
        passwordsGenerated+=1;
        return pwd;
    }

    public int pwCount(){     
        return passwordsGenerated;
    }

    public static void main(String[] args) {
        frq5p2 pw1 = new frq5p2(4,"chs");     
        System.out.println(pw1.pwGen());
        System.out.println(pw1.pwCount());
        System.out.println(pw1.pwGen());
        System.out.println(pw1.pwCount());
        frq5p2 pw2 = new frq5p2(6);
        System.out.println(pw2.pwCount());
        System.out.println(pw2.pwGen());
        System.out.println(pw2.pwCount());
        System.out.println(pw1.pwCount());
    }
}
```
- Learned more about creating instances of classes and using constructors in them 
- Concatenation and especially mutator methods were essential to the completion of this frq
- Part 2 required me to practice of overloaded constructors and for loops again
- First frq to start using the Math.random() method 

# Unit 6
## Part 1
```java
public class WordList {

  public void checker() {
    String[] words = {"ten", "fading", "post", "card", "thunder", "hinge", "trailing", "batting"};

    for (String word : words) {
      if(word.lastIndexOf("ing") == word.length() - 3) {
        System.out.println(word);
      }
    }
  }
}
```
## Part 2
```java
public class frq6p2 {
private int[] itemsSold;

private double[] wages;

//constructor is just kept for demonstrating the code output

public frq6p2()

{

itemsSold = new int[] {48,50,37,62,38,70,55,37,64,60};

wages = new double[10];

}
public double computeBonusThreshold()
{

int highest = itemsSold[0];

int lowest = itemsSold[0];

int sumOfItemsSold = itemsSold[0];
double bonusThreshold =0;

//iterate over items , find sum of items sold and highest and lowest

for (int i = 1; i < itemsSold.length ; i++)
{
sumOfItemsSold += itemsSold[i];
if(itemsSold[i] > highest)
highest = itemsSold[i];
if(itemsSold[i] < lowest )
lowest = itemsSold[i];
}
bonusThreshold = (sumOfItemsSold - lowest - highest ) / (itemsSold.length -2.0);
return bonusThreshold;
}
public void computeWages(double fixedWage, double perItemWage)
{
double bonusThresholdForWages = computeBonusThreshold();
for (int i = 0; i < wages.length ; i++)
{
wages[i] = fixedWage + ( itemsSold[i] * perItemWage);
if(itemsSold[i] > bonusThresholdForWages)
{
wages[i] = wages[i] * 1.1 ; //which is 10 % extra of current wage of employee
}
}
}
public void printWages()
{
for (int i = 0; i < wages.length ; i++)
{
System.out.printf("Employee =%d , ItemsSold = %d, Wage = %.2f\n",i,itemsSold[i], wages[i]);
}
}
}
```
- Started using enhanced for loops due to their efficiency when working with arrays 
- Substring method was also useful for making tests 
- Part 2 had more to do with defining arrays 
- enhanced for loop is made alongside an enhanced for loop to iterate through indexes of array
- Had to create an instance of the class and use a testor method on it to get the output we want 

# Unit 7
```java
import java.util.ArrayList;

public class UserName {

  // The list of possible user names, based on a user’s first and last names and initialized by the constructor.
  private ArrayList<String> possibleNames = new ArrayList<String>();
  private String firstName;
  private String lastName;

  /** Constructs a UserName object as described in part (a).
  * Precondition: firstName and lastName have length greater than 0
  * and contain only uppercase and lowercase letters.
  */

  public boolean alphabetical(String string) {
    for (int i = 0; i < string.length(); i++) {
      if (Character.isLetter(string.charAt(i)) == false) {
        return false;
      }
    }
    return true;
  }

  //part A
  public UserName(String firstName, String lastName) {
    this.firstName = firstName;
    this.lastName = lastName; 
    if (firstName.length() > 0 && lastName.length() > 0) {
      if (alphabetical(firstName) && alphabetical(lastName)) {
        for (int i = 1; i <= this.firstName.length(); i++) {
         possibleNames.add(this.lastName + this.firstName.substring(0, i));
        }
      }
    } else {
      System.out.println("The names provided do not fit the guidelines.");
    }
  }
  

  public void printNames () {
    for (String string: possibleNames) {
      System.out.print(string + " ,");
    }
  }

  /** Returns true if arr contains name, and false otherwise. */

  public boolean isUsed(String name, String[] arr) {  
    for (String string: arr) {
      if (name == string) {
        return true;
      }
    }
    return false;
  }

  /** Removes strings from possibleNames that are found in usedNames as described in part (b).
  */

  //part B
  public void setAvailableUserNames(String[] usedNames) { 
    for (int i = 0; i < possibleNames.size(); i++) {
      if (isUsed(possibleNames.get(i), usedNames)) {
        possibleNames.remove(i);
        i--;
      }
    }
  }
}
```
- Learned that I can use for loops to iterate through an ArrayList
- Realized that I can use methods like add, remove, and equals on ArrayList
- Started to better understand how to test each index in the and ArrayList

# FRQ 8
## Plot 
```java
public class Plot {

private String cropType;
private int cropYield;

public Plot(String crop, int yield)
{
   this.cropType = crop;
   this.cropYield = yield;
}
public String getCropType()
{
return cropType;
}
public int getCropYield()
{
return cropYield;
}
public String toString() {
   return this.cropType+", "+this.getCropYield();
}
}
```
## Experimental Farm
```java
public class ExperimentalFarm{

private Plot[][] farmPlots;

public ExperimentalFarm(Plot[][] p)

{
   this.farmPlots = p;
}

public Plot getHighestYield(String c)
{
   Plot plot = null;
   int highest = this.farmPlots[0][0].getCropYield();
   for(int i=0;i<4;i++)
   {
      for(int j=0;j<3;j++)
      {
         if(farmPlots[i][j].getCropType().equalsIgnoreCase(c) && farmPlots[i][j].getCropYield()>highest)
         {
            highest = farmPlots[i][j].getCropYield();
            plot = farmPlots[i][j];
         }
      }
   }
   if(plot != null)
   return plot;
   else
   return null;
}

public boolean sameCrop(int col)
{   
   boolean check = true;;
   String crop = farmPlots[0][col].getCropType();
   for(int i=0;i<4;i++)
   {
      if(!farmPlots[i][col].getCropType().equalsIgnoreCase(crop))
         {
         check = false;
         break;
         }
   }
   return check;
}
}
```
- Using boolean primitive data type to work in tangent with for loop
- Nested for loops are being utilized in order to iterate through the many rows of crops 
- Somewhat represents how compound boolean expressions can be used to make tests 
- All in all, especially in the experimental farm part, showing how can move through 2D array

# Unit 9
## Main 
```java
    else if(option == 11){
            //FRQ part 1
      //part a
      Book book1 = new Book("Frankenstein", "Mary Shelley");
      PictureBook book2 = new PictureBook("The Wonderful Wizard of Oz", "L. Frank Baum", "W. W. Denslow");

      //part b
      ArrayList<Book> myLibrary = new ArrayList<Book>();
      /* missing code */
      myLibrary.add(book1);
      myLibrary.add(book2);
      System.out.println(myLibrary);

      //part c
      BookListing listing1 = new BookListing(book1, 10.99);
      listing1.printDescription();
      BookListing listing2 = new BookListing(book2, 12.99);
      listing2.printDescription();
    }
    else if(option == 12){
      Scanner inpp = new Scanner(System.in);
      System.out.println("What does your animal eat?");
      String y = inpp.nextLine();        
      //frq5_2 pw1Frq5_2 = new frq5_2(x,y);
      System.out.println("What type of animal is it?");
      String z = inpp.nextLine();
      System.out.println("What is its name?");
      String x = inpp.nextLine();
      Animal hello = new Animal(y,z,x);
      System.out.println(hello.toString());   
    }
```
- Just showing what is running in main due to the length of this frq 
- The purpose of this frq was to test usage of inheritance
- I learned a lot about how to create extensions of parent classes and that each extension takes the default values of the parent while also allowing you to make changes to those values in each specific child class 
- Super class methods became used to initialize variables inherited from parent class 
- Also learned I can use toString method to bring out desired results, inherited from parent class

# FRQ 10
```java
public class NumberSystem {

  /** Precondition: a and b are positive integers.
  * Returns the greatest common factor of a and b, as described in part (a).
  */
  public static int gcf(int a, int b) { 
    if (a % b == 0) {
      return b;
    } else {
      return gcf(b, a % b);
    }
  }

  /** Precondition: numerator and denominator are positive integers.
  * Reduces the fraction numerator / denominator
  * and prints the result, as described in part (b).*/
  public static void reduceFraction(int numerator, int denominator) { 
    int gcf = gcf(numerator, denominator);
    int new_num = numerator / gcf;
    int new_den = denominator / gcf;

    if (new_den == 1) {
      System.out.println(new_num);
    } else {
      System.out.println(new_num + "/" + new_den);
    }
  }

}
```
- Requires good knowledge of how to use recursion for algorithmic progression
- Simple math operations to find GCF
- Can then divide both the new denominator and numerator by the gcf to get the reduced fraction 