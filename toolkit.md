# 28-Day Java Beginner's Learning Toolkit

## Week 1: Java Foundations

### Day 1: Setting Up & Hello World
**Topic**: Environment setup and your first program

**Concept**: Java is a platform-independent language that runs on the Java Virtual Machine (JVM).

**Code Snippet**:
```java
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Hello, World!");
        System.out.println("Welcome to Java!");
    }
}
```

**Test Questions**:
1. What does `public static void main(String[] args)` mean?
2. Write a program that prints your name and age on separate lines.
3. What is the difference between `print()` and `println()`?

---

### Day 2: Variables and Data Types
**Topic**: Primitive data types and variable declaration

**Concept**: Java has 8 primitive types: byte, short, int, long, float, double, char, boolean.

**Code Snippet**:
```java
public class DataTypes {
    public static void main(String[] args) {
        int age = 25;
        double price = 19.99;
        char grade = 'A';
        boolean isStudent = true;
        String name = "John";
        
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Price: $" + price);
    }
}
```

**Test Questions**:
1. Declare variables for storing a person's height (in meters), weight (in kg), and initials.
2. What happens if you assign a decimal value to an int variable?
3. Calculate the area of a rectangle with length 5.5 and width 3.2.

---

### Day 3: Operators
**Topic**: Arithmetic, comparison, and logical operators

**Concept**: Operators perform operations on variables and values.

**Code Snippet**:
```java
public class Operators {
    public static void main(String[] args) {
        int a = 10, b = 3;
        
        System.out.println("Addition: " + (a + b));
        System.out.println("Division: " + (a / b));
        System.out.println("Modulus: " + (a % b));
        
        boolean result = (a > b) && (b > 0);
        System.out.println("Result: " + result);
    }
}
```

**Test Questions**:
1. Write a program to calculate the average of three numbers.
2. What is the difference between `==` and `=`?
3. Use the modulus operator to check if a number is even or odd.

---

### Day 4: Taking User Input
**Topic**: Scanner class for reading input

**Concept**: The Scanner class allows you to read user input from the console.

**Code Snippet**:
```java
import java.util.Scanner;

public class UserInput {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        System.out.print("Enter your name: ");
        String name = scanner.nextLine();
        
        System.out.print("Enter your age: ");
        int age = scanner.nextInt();
        
        System.out.println("Hello " + name + ", you are " + age + " years old.");
        scanner.close();
    }
}
```

**Test Questions**:
1. Create a program that takes two numbers as input and displays their sum.
2. What does `scanner.close()` do and why is it important?
3. Write a program that converts Celsius to Fahrenheit based on user input.

---

### Day 5: If-Else Statements
**Topic**: Conditional statements and decision making

**Concept**: If-else statements control the flow of execution based on conditions.

**Code Snippet**:
```java
import java.util.Scanner;

public class Conditions {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter your score: ");
        int score = scanner.nextInt();
        
        if (score >= 90) {
            System.out.println("Grade: A");
        } else if (score >= 80) {
            System.out.println("Grade: B");
        } else if (score >= 70) {
            System.out.println("Grade: C");
        } else {
            System.out.println("Grade: F");
        }
        scanner.close();
    }
}
```

**Test Questions**:
1. Write a program to check if a number is positive, negative, or zero.
2. Create a simple calculator that takes two numbers and an operator (+, -, *, /).
3. Write a program to find the largest of three numbers.

---

### Day 6: Switch Statements
**Topic**: Multi-way branching with switch

**Concept**: Switch statements provide a cleaner way to handle multiple conditions.

**Code Snippet**:
```java
import java.util.Scanner;

public class SwitchDemo {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        System.out.print("Enter day (1-7): ");
        int day = scanner.nextInt();
        
        switch (day) {
            case 1: System.out.println("Monday"); break;
            case 2: System.out.println("Tuesday"); break;
            case 3: System.out.println("Wednesday"); break;
            case 4: System.out.println("Thursday"); break;
            case 5: System.out.println("Friday"); break;
            case 6: System.out.println("Saturday"); break;
            case 7: System.out.println("Sunday"); break;
            default: System.out.println("Invalid day");
        }
        scanner.close();
    }
}
```

**Test Questions**:
1. Create a menu-driven program using switch (1: Add, 2: Subtract, 3: Exit).
2. What happens if you forget the `break` statement?
3. Write a program that converts month numbers (1-12) to month names.

---

### Day 7: Week 1 Review & Mini Project
**Topic**: Consolidate Week 1 concepts

**Mini Project**: Simple Calculator
```java
import java.util.Scanner;

public class SimpleCalculator {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        System.out.println("=== Simple Calculator ===");
        System.out.print("Enter first number: ");
        double num1 = scanner.nextDouble();
        
        System.out.print("Enter operator (+, -, *, /): ");
        char operator = scanner.next().charAt(0);
        
        System.out.print("Enter second number: ");
        double num2 = scanner.nextDouble();
        
        double result = 0;
        
        switch (operator) {
            case '+': result = num1 + num2; break;
            case '-': result = num1 - num2; break;
            case '*': result = num1 * num2; break;
            case '/': 
                if (num2 != 0) {
                    result = num1 / num2;
                } else {
                    System.out.println("Error: Division by zero!");
                    scanner.close();
                    return;
                }
                break;
            default:
                System.out.println("Invalid operator!");
                scanner.close();
                return;
        }
        
        System.out.println("Result: " + result);
        scanner.close();
    }
}
```

**Test Questions**:
1. Enhance the calculator to handle multiple operations in a loop.
2. Add input validation to ensure valid numbers are entered.
3. Create a grade calculator that takes multiple test scores.

---

## Week 2: Loops and Arrays

### Day 8: While Loop
**Topic**: Repetition with while loops

**Concept**: While loops repeat code as long as a condition is true.

**Code Snippet**:
```java
public class WhileLoop {
    public static void main(String[] args) {
        int count = 1;
        
        while (count <= 5) {
            System.out.println("Count: " + count);
            count++;
        }
        
        // Sum of first 10 numbers
        int sum = 0;
        int i = 1;
        while (i <= 10) {
            sum += i;
            i++;
        }
        System.out.println("Sum: " + sum);
    }
}
```

**Test Questions**:
1. Write a program to print all even numbers from 1 to 20.
2. Create a number guessing game using a while loop.
3. Calculate the factorial of a number using a while loop.

---

### Day 9: For Loop
**Topic**: Counter-controlled loops with for

**Concept**: For loops are ideal when you know how many iterations you need.

**Code Snippet**:
```java
public class ForLoop {
    public static void main(String[] args) {
        // Print numbers 1 to 10
        for (int i = 1; i <= 10; i++) {
            System.out.print(i + " ");
        }
        System.out.println();
        
        // Multiplication table
        int num = 5;
        for (int i = 1; i <= 10; i++) {
            System.out.println(num + " x " + i + " = " + (num * i));
        }
    }
}
```

**Test Questions**:
1. Print a multiplication table for numbers 1 to 5.
2. Calculate the sum of all numbers divisible by 3 between 1 and 100.
3. Print a pattern of stars in a triangle shape.

---

### Day 10: Do-While Loop & Break/Continue
**Topic**: Post-test loops and loop control

**Concept**: Do-while executes at least once; break exits loops, continue skips iterations.

**Code Snippet**:
```java
import java.util.Scanner;

public class DoWhileLoop {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        int choice;
        
        do {
            System.out.println("\n1. Say Hello");
            System.out.println("2. Exit");
            System.out.print("Enter choice: ");
            choice = scanner.nextInt();
            
            if (choice == 1) {
                System.out.println("Hello!");
            }
        } while (choice != 2);
        
        // Using break and continue
        for (int i = 1; i <= 10; i++) {
            if (i == 5) continue; // Skip 5
            if (i == 8) break;    // Stop at 8
            System.out.print(i + " ");
        }
        scanner.close();
    }
}
```

**Test Questions**:
1. Create a menu system that loops until the user chooses to exit.
2. Print all numbers from 1 to 50, but skip multiples of 5.
3. Write a program to find the first number divisible by both 7 and 13.

---

### Day 11: Arrays - Introduction
**Topic**: Creating and accessing arrays

**Concept**: Arrays store multiple values of the same type in a single variable.

**Code Snippet**:
```java
public class ArrayBasics {
    public static void main(String[] args) {
        // Declare and initialize
        int[] numbers = {10, 20, 30, 40, 50};
        
        // Access elements
        System.out.println("First element: " + numbers[0]);
        System.out.println("Array length: " + numbers.length);
        
        // Loop through array
        for (int i = 0; i < numbers.length; i++) {
            System.out.println("Element " + i + ": " + numbers[i]);
        }
        
        // Create array with size
        String[] names = new String[3];
        names[0] = "Alice";
        names[1] = "Bob";
        names[2] = "Charlie";
    }
}
```

**Test Questions**:
1. Create an array of 5 numbers and calculate their average.
2. Find the largest and smallest elements in an array.
3. Write a program to reverse an array.

---

### Day 12: Array Operations
**Topic**: Searching, sorting, and manipulating arrays

**Concept**: Common array operations for data processing.

**Code Snippet**:
```java
import java.util.Arrays;

public class ArrayOperations {
    public static void main(String[] args) {
        int[] numbers = {5, 2, 8, 1, 9};
        
        // Sort array
        Arrays.sort(numbers);
        System.out.println("Sorted: " + Arrays.toString(numbers));
        
        // Search for element
        int target = 8;
        boolean found = false;
        for (int i = 0; i < numbers.length; i++) {
            if (numbers[i] == target) {
                System.out.println("Found " + target + " at index " + i);
                found = true;
                break;
            }
        }
        
        // Copy array
        int[] copy = Arrays.copyOf(numbers, numbers.length);
    }
}
```

**Test Questions**:
1. Write a program to find if an array contains duplicates.
2. Merge two sorted arrays into one sorted array.
3. Count how many times a specific number appears in an array.

---

### Day 13: Enhanced For Loop & 2D Arrays
**Topic**: For-each loop and multi-dimensional arrays

**Concept**: Simplified iteration and working with matrices.

**Code Snippet**:
```java
public class AdvancedArrays {
    public static void main(String[] args) {
        // Enhanced for loop
        int[] numbers = {1, 2, 3, 4, 5};
        for (int num : numbers) {
            System.out.print(num + " ");
        }
        System.out.println();
        
        // 2D Array
        int[][] matrix = {
            {1, 2, 3},
            {4, 5, 6},
            {7, 8, 9}
        };
        
        for (int i = 0; i < matrix.length; i++) {
            for (int j = 0; j < matrix[i].length; j++) {
                System.out.print(matrix[i][j] + " ");
            }
            System.out.println();
        }
    }
}
```

**Test Questions**:
1. Use enhanced for loop to sum all elements in an array.
2. Create a 3x3 matrix and find the sum of diagonal elements.
3. Write a program to transpose a 2D array.

---

### Day 14: Week 2 Review & Mini Project
**Topic**: Loops and arrays practice

**Mini Project**: Student Grade Manager
```java
import java.util.Scanner;

public class GradeManager {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        System.out.print("Enter number of students: ");
        int n = scanner.nextInt();
        
        String[] names = new String[n];
        int[] scores = new int[n];
        
        // Input data
        for (int i = 0; i < n; i++) {
            System.out.print("Enter name of student " + (i + 1) + ": ");
            names[i] = scanner.next();
            System.out.print("Enter score: ");
            scores[i] = scanner.nextInt();
        }
        
        // Calculate average
        int sum = 0;
        for (int score : scores) {
            sum += score;
        }
        double average = (double) sum / n;
        
        // Find highest score
        int maxScore = scores[0];
        String topStudent = names[0];
        for (int i = 1; i < n; i++) {
            if (scores[i] > maxScore) {
                maxScore = scores[i];
                topStudent = names[i];
            }
        }
        
        // Display results
        System.out.println("\n=== Results ===");
        System.out.println("Average score: " + average);
        System.out.println("Top student: " + topStudent + " (" + maxScore + ")");
        
        scanner.close();
    }
}
```

**Test Questions**:
1. Modify the program to display grades (A, B, C, D, F) for each student.
2. Add functionality to find the lowest score.
3. Sort and display students by their scores.

---

## Week 3: Methods and Strings

### Day 15: Methods - Basics
**Topic**: Creating and calling methods

**Concept**: Methods are reusable blocks of code that perform specific tasks.

**Code Snippet**:
```java
public class MethodBasics {
    
    // Method with no parameters and no return
    public static void greet() {
        System.out.println("Hello, World!");
    }
    
    // Method with parameters
    public static void greetUser(String name) {
        System.out.println("Hello, " + name + "!");
    }
    
    // Method with return value
    public static int add(int a, int b) {
        return a + b;
    }
    
    public static void main(String[] args) {
        greet();
        greetUser("Alice");
        int sum = add(5, 3);
        System.out.println("Sum: " + sum);
    }
}
```

**Test Questions**:
1. Create a method that calculates the square of a number.
2. Write a method that checks if a number is even and returns a boolean.
3. Create a method that prints a pattern of stars based on input size.

---

### Day 16: Methods - Advanced
**Topic**: Method overloading and variable scope

**Concept**: Multiple methods can have the same name with different parameters.

**Code Snippet**:
```java
public class MethodOverloading {
    
    // Overloaded methods
    public static int multiply(int a, int b) {
        return a * b;
    }
    
    public static double multiply(double a, double b) {
        return a * b;
    }
    
    public static int multiply(int a, int b, int c) {
        return a * b * c;
    }
    
    // Method with array parameter
    public static int sumArray(int[] numbers) {
        int sum = 0;
        for (int num : numbers) {
            sum += num;
        }
        return sum;
    }
    
    public static void main(String[] args) {
        System.out.println(multiply(5, 3));
        System.out.println(multiply(2.5, 4.0));
        System.out.println(multiply(2, 3, 4));
        
        int[] arr = {1, 2, 3, 4, 5};
        System.out.println("Sum: " + sumArray(arr));
    }
}
```

**Test Questions**:
1. Create overloaded methods for calculating area (circle, rectangle, triangle).
2. Write a method that finds the maximum value in an array.
3. Create a method that checks if a string is a palindrome.

---

### Day 17: String Basics
**Topic**: String creation and basic operations

**Concept**: Strings are objects that represent sequences of characters.

**Code Snippet**:
```java
public class StringBasics {
    public static void main(String[] args) {
        String str1 = "Hello";
        String str2 = "World";
        
        // Concatenation
        String message = str1 + " " + str2;
        System.out.println(message);
        
        // Length
        System.out.println("Length: " + message.length());
        
        // Character at index
        System.out.println("First char: " + message.charAt(0));
        
        // Substring
        System.out.println("Substring: " + message.substring(0, 5));
        
        // Comparison
        String s1 = "hello";
        String s2 = "hello";
        System.out.println("Equal: " + s1.equals(s2));
        System.out.println("Ignore case: " + s1.equalsIgnoreCase("HELLO"));
    }
}
```

**Test Questions**:
1. Write a program to count vowels in a string.
2. Create a method that reverses a string.
3. Check if two strings are anagrams of each other.

---

### Day 18: String Methods
**Topic**: Common string manipulation methods

**Concept**: Java provides many built-in methods for string operations.

**Code Snippet**:
```java
public class StringMethods {
    public static void main(String[] args) {
        String text = "  Java Programming  ";
        
        // Trim whitespace
        System.out.println("Trimmed: '" + text.trim() + "'");
        
        // Case conversion
        System.out.println("Upper: " + text.toUpperCase());
        System.out.println("Lower: " + text.toLowerCase());
        
        // Replace
        String replaced = text.replace("Java", "Python");
        System.out.println("Replaced: " + replaced);
        
        // Contains
        System.out.println("Contains 'Java': " + text.contains("Java"));
        
        // Split
        String sentence = "Hello,World,Java";
        String[] words = sentence.split(",");
        for (String word : words) {
            System.out.println(word);
        }
        
        // StartsWith, EndsWith
        String filename = "document.pdf";
        System.out.println("Is PDF: " + filename.endsWith(".pdf"));
    }
}
```

**Test Questions**:
1. Write a program to count words in a sentence.
2. Remove all spaces from a string.
3. Create a method that capitalizes the first letter of each word.

---

### Day 19: StringBuilder & String Formatting
**Topic**: Efficient string building and formatting

**Concept**: StringBuilder is more efficient for multiple string modifications.

**Code Snippet**:
```java
public class StringBuilderDemo {
    public static void main(String[] args) {
        // StringBuilder
        StringBuilder sb = new StringBuilder("Hello");
        sb.append(" World");
        sb.append("!");
        System.out.println(sb.toString());
        
        sb.insert(5, ",");
        System.out.println(sb);
        
        sb.delete(5, 6);
        System.out.println(sb);
        
        sb.reverse();
        System.out.println(sb);
        
        // String formatting
        String name = "John";
        int age = 25;
        double salary = 50000.50;
        
        String formatted = String.format("Name: %s, Age: %d, Salary: $%.2f", 
                                        name, age, salary);
        System.out.println(formatted);
    }
}
```

**Test Questions**:
1. Use StringBuilder to create a string of numbers from 1 to 100 separated by commas.
2. Format a receipt with aligned columns for items and prices.
3. Write a method that removes duplicate characters from a string.

---

### Day 20: Regular Expressions (Intro)
**Topic**: Pattern matching with regex

**Concept**: Regular expressions are powerful for pattern matching in strings.

**Code Snippet**:
```java
import java.util.regex.*;

public class RegexIntro {
    public static void main(String[] args) {
        String email = "user@example.com";
        String phone = "123-456-7890";
        
        // Simple pattern matching
        System.out.println("Has @: " + email.matches(".*@.*"));
        
        // Email validation (simplified)
        String emailPattern = "^[A-Za-z0-9+_.-]+@[A-Za-z0-9.-]+$";
        System.out.println("Valid email: " + email.matches(emailPattern));
        
        // Extract numbers
        String text = "I have 5 apples and 10 oranges";
        Pattern pattern = Pattern.compile("\\d+");
        Matcher matcher = pattern.matcher(text);
        
        while (matcher.find()) {
            System.out.println("Found number: " + matcher.group());
        }
    }
}
```

**Test Questions**:
1. Write a regex to validate a phone number format (XXX-XXX-XXXX).
2. Extract all words starting with a capital letter from a string.
3. Validate a password (minimum 8 chars, at least one digit).

---

### Day 21: Week 3 Review & Mini Project
**Topic**: Methods and strings integration

**Mini Project**: Text Analyzer
```java
import java.util.Scanner;

public class TextAnalyzer {
    
    public static int countWords(String text) {
        if (text == null || text.trim().isEmpty()) return 0;
        return text.trim().split("\\s+").length;
    }
    
    public static int countVowels(String text) {
        int count = 0;
        String vowels = "aeiouAEIOU";
        for (char c : text.toCharArray()) {
            if (vowels.indexOf(c) != -1) count++;
        }
        return count;
    }
    
    public static String reverseWords(String text) {
        String[] words = text.split("\\s+");
        StringBuilder reversed = new StringBuilder();
        for (int i = words.length - 1; i >= 0; i--) {
            reversed.append(words[i]);
            if (i > 0) reversed.append(" ");
        }
        return reversed.toString();
    }
    
    public static String findLongestWord(String text) {
        String[] words = text.split("\\s+");
        String longest = "";
        for (String word : words) {
            if (word.length() > longest.length()) {
                longest = word;
            }
        }
        return longest;
    }
    
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        
        System.out.println("=== Text Analyzer ===");
        System.out.print("Enter text: ");
        String text = scanner.nextLine();
        
        System.out.println("\n--- Analysis ---");
        System.out.println("Character count: " + text.length());
        System.out.println("Word count: " + countWords(text));
        System.out.println("Vowel count: " + countVowels(text));
        System.out.println("Longest word: " + findLongestWord(text));
        System.out.println("Reversed words: " + reverseWords(text));
        System.out.println("Uppercase: " + text.toUpperCase());
        
        scanner.close();
    }
}
```

**Test Questions**:
1. Add a method to count consonants.
2. Create a method to find the most frequent word.
3. Add functionality to remove all punctuation from the text.

---

## Week 4: Object-Oriented Programming

### Day 22: Classes and Objects
**Topic**: Introduction to OOP concepts

**Concept**: Classes are blueprints for creating objects.

**Code Snippet**:
```java
class Student {
    // Instance variables (attributes)
    String name;
    int age;
    double gpa;
    
    // Constructor
    public Student(String name, int age, double gpa) {
        this.name = name;
        this.age = age;
        this.gpa = gpa;
    }
    
    // Method
    public void displayInfo() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("GPA: " + gpa);
    }
}

public class ClassDemo {
    public static void main(String[] args) {
        // Create objects
        Student student1 = new Student("Alice", 20, 3.8);
        Student student2 = new Student("Bob", 22, 3.5);
        
        student1.displayInfo();
        System.out.println();
        student2.displayInfo();
    }
}
```

**Test Questions**:
1. Create a `Book` class with title, author, and price attributes.
2. Add a method to apply a discount to the book price.
3. Create multiple book objects and find the most expensive one.

---

### Day 23: Encapsulation & Access Modifiers
**Topic**: Data hiding and getters/setters

**Concept**: Encapsulation protects data by restricting direct access.

**Code Snippet**:
```java
class BankAccount {
    private String accountNumber;
    private double balance;
    
    public BankAccount(String accountNumber, double initialBalance) {
        this.accountNumber = accountNumber;
        this.balance = initialBalance;
    }
    
    // Getter
    public double getBalance() {
        return balance;
    }
    
    // Setter with validation
    public void deposit(double amount) {
        if (amount > 0) {
            balance += amount;
            System.out.println("Deposited: $" + amount);
        } else {
            System.out.println("Invalid amount!");
        }
    }
    
    public void withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            System.out.println("Withdrawn: $" + amount);
        } else {
            System.out.println("Insufficient funds or invalid amount!");
        }
    }
}

public class EncapsulationDemo {
    public static void main(String[] args) {
        BankAccount account = new BankAccount("12345", 1000);
        account.deposit(500);
        account.withdraw(300);
        System.out.println("Balance: $" + account.getBalance());
    }
}
```

**Test Questions**:
1. Create a `Person` class with private age field and validation in setter.
2. Why can't we directly access `balance` from outside the class?
3. Create a `Rectangle` class with length and width, ensuring they're always positive.

---

### Day 24: Constructors & Method Overloading
**Topic**: Multiple constructors and methods

**Concept**: Constructors initialize objects; overloading provides flexibility.

**Code Snippet**:
```java
class Product {
    private String name;
    private double price;
    private int quantity;
    
    // Default constructor
    public Product() {
        this.name = "Unknown";
        this.price = 0.0;
        this.quantity = 0;
    }
    
    // Parameterized constructor
    public Product(String name, double price) {
        this.name = name;
        this.price = price;
        this.quantity = 1;
    }
    
    // Full constructor
    public Product(String name, double price, int quantity) {
        this.name = name;
        this.price = price;
        this.quantity = quantity;
    }
    
    // Overloaded method
    public double calculateTotal() {
        return price * quantity;
    }
    
    public double calculateTotal(double discount) {
        return (price * quantity) * (1 - discount/100);
    }
    
    public void display() {
        System.out.printf("%s - $%.2f x %d = $%.2f%n", 
                         name, price, quantity, calculateTotal());
    }
}

public class ConstructorDemo {
    public static void main(String[] args) {
        Product p1 = new Product();
        Product p2 = new Product("Laptop", 999.99);
        Product p3 = new Product("Mouse", 25.50, 3);
        
        p3.display();
        System.out.println("With 10% discount: $" + p3.calculateTotal(10));
    }
}
```

**Test Questions**:
1. Create a `Car` class with multiple constructors.
2. Add overloaded `drive()` methods with different parameters.
3. Why is constructor overloading useful in real-world applications?

---

### Day 25: Inheritance
**Topic**: Creating class hierarchies

**Concept**: Inheritance allows a class to inherit properties and methods from another class.

**Code Snippet**:
```java
// Parent class
class Animal {
    protected String name;
    protected int age;
    
    public Animal(String name, int age) {
        this.name = name;
        this.age = age;
    }
    
    public void eat() {
        System.out.println(name + " is eating.");
    }
    
    public void sleep() {
        System.out.println(name + " is sleeping.");
    }
}

// Child class
class Dog extends Animal {
    private String breed;
    
    public Dog(String name, int age, String breed) {
        super(name, age);  // Call parent constructor
        this.breed = breed;
    }
    
    public void bark() {
        System.out.println(name + " says: Woof!");
    }
    
    public void displayInfo() {
        System.out.println("Name: " + name);
        System.out.println("Age: " + age);
        System.out.println("Breed: " + breed);
    }
}

class Cat extends Animal {
    private boolean isIndoor;
    
    public Cat(String name, int age, boolean isIndoor) {
        super(name, age);
        this.isIndoor = isIndoor;
    }
    
    public void meow() {
        System.out.println(name + " says: Meow!");
    }
}

public class InheritanceDemo {
    public static void main(String[] args) {
        Dog dog = new Dog("Buddy", 3, "Golden Retriever");
        dog.displayInfo();
        dog.eat();
        dog.bark();
        
        System.out.println();
        
        Cat cat = new Cat("Whiskers", 2, true);
        cat.eat();
        cat.meow();
    }
}
```

**Test Questions**:
1. Create a `Vehicle` parent class and `Car` and `Bike` child classes.
2. What is the purpose of the `super` keyword?
3. Create an `Employee` and `Manager` class hierarchy with salary calculations.

---

### Day 26: Polymorphism & Method Overriding
**Topic**: Dynamic method dispatch and overriding

**Concept**: Polymorphism allows objects to take many forms; overriding replaces parent methods.

**Code Snippet**:
```java
class Shape {
    public void draw() {
        System.out.println("Drawing a shape");
    }
    
    public double calculateArea() {
        return 0.0;
    }
}

class Circle extends Shape {
    private double radius;
    
    public Circle(double radius) {
        this.radius = radius;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a circle");
    }
    
    @Override
    public double calculateArea() {
        return Math.PI * radius * radius;
    }
}

class Rectangle extends Shape {
    private double length;
    private double width;
    
    public Rectangle(double length, double width) {
        this.length = length;
        this.width = width;
    }
    
    @Override
    public void draw() {
        System.out.println("Drawing a rectangle");
    }
    
    @Override
    public double calculateArea() {
        return length * width;
    }
}

public class PolymorphismDemo {
    public static void main(String[] args) {
        // Polymorphism in action
        Shape shape1 = new Circle(5);
        Shape shape2 = new Rectangle(4, 6);
        
        shape1.draw();
        System.out.println("Area: " + shape1.calculateArea());
        
        shape2.draw();
        System.out.println("Area: " + shape2.calculateArea());
        
        // Array of shapes
        Shape[] shapes = {new Circle(3), new Rectangle(5, 2), new Circle(7)};
        for (Shape shape : shapes) {
            shape.draw();
            System.out.println("Area: " + shape.calculateArea());
            System.out.println();
        }
    }
}
```

**Test Questions**:
1. What's the difference between overloading and overriding?
2. Create a payment system with different payment methods (Credit, Debit, PayPal).
3. Why do we use `@Override` annotation?

---

### Day 27: Abstract Classes & Interfaces
**Topic**: Abstraction and contracts

**Concept**: Abstract classes provide partial implementation; interfaces define contracts.

**Code Snippet**:
```java
// Abstract class
abstract class Account {
    protected String accountNumber;
    protected double balance;
    
    public Account(String accountNumber, double balance) {
        this.accountNumber = accountNumber;
        this.balance = balance;
    }
    
    // Abstract method (no implementation)
    public abstract void calculateInterest();
    
    // Concrete method
    public void deposit(double amount) {
        balance += amount;
        System.out.println("Deposited: $" + amount);
    }
    
    public double getBalance() {
        return balance;
    }
}

class SavingsAccount extends Account {
    private double interestRate = 0.05;
    
    public SavingsAccount(String accountNumber, double balance) {
        super(accountNumber, balance);
    }
    
    @Override
    public void calculateInterest() {
        double interest = balance * interestRate;
        balance += interest;
        System.out.println("Interest added: $" + interest);
    }
}

// Interface
interface Payable {
    void processPayment(double amount);
    String getPaymentDetails();
}

class CreditCard implements Payable {
    private String cardNumber;
    private double limit;
    
    public CreditCard(String cardNumber, double limit) {
        this.cardNumber = cardNumber;
        this.limit = limit;
    }
    
    @Override
    public void processPayment(double amount) {
        if (amount <= limit) {
            System.out.println("Payment processed: $" + amount);
            limit -= amount;
        } else {
            System.out.println("Payment failed: Exceeds limit");
        }
    }
    
    @Override
    public String getPaymentDetails() {
        return "Credit Card: " + cardNumber.substring(12);
    }
}

public class AbstractDemo {
    public static void main(String[] args) {
        SavingsAccount savings = new SavingsAccount("SA001", 1000);
        savings.deposit(500);
        savings.calculateInterest();
        System.out.println("Balance: $" + savings.getBalance());
        
        System.out.println();
        
        Payable payment = new CreditCard("1234567812345678", 5000);
        System.out.println(payment.getPaymentDetails());
        payment.processPayment(200);
    }
}
```

**Test Questions**:
1. When would you use an abstract class vs an interface?
2. Create an interface `Drawable` and implement it in multiple shape classes.
3. Can an abstract class have constructors? Why or why not?

---

### Day 28: Final Project - Library Management System
**Topic**: Putting it all together

**Final Project**: Complete Library Management System
```java
import java.util.ArrayList;
import java.util.Scanner;

// Book class
class Book {
    private String isbn;
    private String title;
    private String author;
    private boolean isAvailable;
    
    public Book(String isbn, String title, String author) {
        this.isbn = isbn;
        this.title = title;
        this.author = author;
        this.isAvailable = true;
    }
    
    public String getIsbn() { return isbn; }
    public String getTitle() { return title; }
    public String getAuthor() { return author; }
    public boolean isAvailable() { return isAvailable; }
    
    public void borrowBook() {
        if (isAvailable) {
            isAvailable = false;
            System.out.println("Book borrowed successfully!");
        } else {
            System.out.println("Book is not available.");
        }
    }
    
    public void returnBook() {
        isAvailable = true;
        System.out.println("Book returned successfully!");
    }
    
    public void displayInfo() {
        System.out.printf("ISBN: %s | Title: %s | Author: %s | Status: %s%n",
                         isbn, title, author, isAvailable ? "Available" : "Borrowed");
    }
}

// Member class
class Member {
    private String memberId;
    private String name;
    private ArrayList<Book> borrowedBooks;
    
    public Member(String memberId, String name) {
        this.memberId = memberId;
        this.name = name;
        this.borrowedBooks = new ArrayList<>();
    }
    
    public String getMemberId() { return memberId; }
    public String getName() { return name; }
    
    public void borrowBook(Book book) {
        if (book.isAvailable()) {
            book.borrowBook();
            borrowedBooks.add(book);
        }
    }
    
    public void returnBook(Book book) {
        if (borrowedBooks.contains(book)) {
            book.returnBook();
            borrowedBooks.remove(book);
        } else {
            System.out.println("This book was not borrowed by this member.");
        }
    }
    
    public void displayBorrowedBooks() {
        if (borrowedBooks.isEmpty()) {
            System.out.println("No books borrowed.");
        } else {
            System.out.println("Borrowed books:");
            for (Book book : borrowedBooks) {
                System.out.println("- " + book.getTitle());
            }
        }
    }
}

// Library class
class Library {
    private ArrayList<Book> books;
    private ArrayList<Member> members;
    
    public Library() {
        books = new ArrayList<>();
        members = new ArrayList<>();
    }
    
    public void addBook(Book book) {
        books.add(book);
        System.out.println("Book added successfully!");
    }
    
    public void registerMember(Member member) {
        members.add(member);
        System.out.println("Member registered successfully!");
    }
    
    public Book findBookByIsbn(String isbn) {
        for (Book book : books) {
            if (book.getIsbn().equals(isbn)) {
                return book;
            }
        }
        return null;
    }
    
    public Member findMemberById(String memberId) {
        for (Member member : members) {
            if (member.getMemberId().equals(memberId)) {
                return member;
            }
        }
        return null;
    }
    
    public void displayAllBooks() {
        if (books.isEmpty()) {
            System.out.println("No books in library.");
        } else {
            System.out.println("\n=== All Books ===");
            for (Book book : books) {
                book.displayInfo();
            }
        }
    }
    
    public void displayAvailableBooks() {
        System.out.println("\n=== Available Books ===");
        boolean found = false;
        for (Book book : books) {
            if (book.isAvailable()) {
                book.displayInfo();
                found = true;
            }
        }
        if (!found) {
            System.out.println("No books available.");
        }
    }
}

// Main application
public class LibraryManagementSystem {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        Library library = new Library();
        
        // Add sample data
        library.addBook(new Book("001", "Java Programming", "John Smith"));
        library.addBook(new Book("002", "Data Structures", "Jane Doe"));
        library.addBook(new Book("003", "Algorithms", "Bob Johnson"));
        
        while (true) {
            System.out.println("\n=== Library Management System ===");
            System.out.println("1. Add Book");
            System.out.println("2. Register Member");
            System.out.println("3. Borrow Book");
            System.out.println("4. Return Book");
            System.out.println("5. Display All Books");
            System.out.println("6. Display Available Books");
            System.out.println("7. Exit");
            System.out.print("Enter choice: ");
            
            int choice = scanner.nextInt();
            scanner.nextLine(); // Consume newline
            
            switch (choice) {
                case 1:
                    System.out.print("Enter ISBN: ");
                    String isbn = scanner.nextLine();
                    System.out.print("Enter Title: ");
                    String title = scanner.nextLine();
                    System.out.print("Enter Author: ");
                    String author = scanner.nextLine();
                    library.addBook(new Book(isbn, title, author));
                    break;
                    
                case 2:
                    System.out.print("Enter Member ID: ");
                    String memberId = scanner.nextLine();
                    System.out.print("Enter Name: ");
                    String name = scanner.nextLine();
                    library.registerMember(new Member(memberId, name));
                    break;
                    
                case 3:
                    System.out.print("Enter Member ID: ");
                    String borrowMemberId = scanner.nextLine();
                    Member borrowMember = library.findMemberById(borrowMemberId);
                    
                    if (borrowMember != null) {
                        System.out.print("Enter Book ISBN: ");
                        String borrowIsbn = scanner.nextLine();
                        Book borrowBook = library.findBookByIsbn(borrowIsbn);
                        
                        if (borrowBook != null) {
                            borrowMember.borrowBook(borrowBook);
                        } else {
                            System.out.println("Book not found.");
                        }
                    } else {
                        System.out.println("Member not found.");
                    }
                    break;
                    
                case 4:
                    System.out.print("Enter Member ID: ");
                    String returnMemberId = scanner.nextLine();
                    Member returnMember = library.findMemberById(returnMemberId);
                    
                    if (returnMember != null) {
                        System.out.print("Enter Book ISBN: ");
                        String returnIsbn = scanner.nextLine();
                        Book returnBook = library.findBookByIsbn(returnIsbn);
                        
                        if (returnBook != null) {
                            returnMember.returnBook(returnBook);
                        } else {
                            System.out.println("Book not found.");
                        }
                    } else {
                        System.out.println("Member not found.");
                    }
                    break;
                    
                case 5:
                    library.displayAllBooks();
                    break;
                    
                case 6:
                    library.displayAvailableBooks();
                    break;
                    
                case 7:
                    System.out.println("Thank you for using the Library Management System!");
                    scanner.close();
                    return;
                    
                default:
                    System.out.println("Invalid choice. Please try again.");
            }
        }
    }
}
```

**Final Assessment Questions**:
1. Add a feature to search books by title or author.
2. Implement a limit on how many books a member can borrow.
3. Add a fine calculation system for late returns.
4. Create a method to display all members and their borrowed books.
5. Implement book categories and search by category.

---

## Congratulations!

You've completed the 28-day Java learning journey! You now have knowledge of:

✅ Java basics (variables, operators, control flow)
✅ Loops and arrays
✅ Methods and string manipulation
✅ Object-oriented programming principles
✅ Inheritance, polymorphism, and abstraction

### Next Steps:
1. **Practice more**: Solve coding challenges on platforms like LeetCode, HackerRank
2. **Learn Collections Framework**: ArrayList, HashMap, HashSet
3. **Explore File I/O**: Reading and writing files
4. **Study Exception Handling**: Try-catch blocks and custom exceptions
5. **Build projects**: Create a calculator app, to-do list, or game
6. **Learn about**: Threads, JDBC (database connectivity), and GUI frameworks

Keep coding and happy learning!