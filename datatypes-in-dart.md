author: Dart Tutorial Team
summary: Learn about all data types in Dart including Numbers, Strings, Booleans, Lists, Maps, Sets, Runes, and Type Conversion
id: datatypes-in-dart
categories: codelab,markdown,programming,dart
environments: Web
status: Published
feedback link: https://github.com/your-repo
analytics account: Google Analytics ID

# Data Types in Dart Tutorial

## Overview
Duration: 0:03:00

Welcome to the comprehensive Data Types in Dart Tutorial! This codelab will teach you everything you need to know about data types in Dart programming language. Data types are fundamental to programming as they help categorize and organize different types of data in your code.

**What you'll learn:**
* Understanding what data types are and their importance
* All built-in data types in Dart (Numbers, Strings, Booleans, Lists, Maps, Sets, Runes, Null)
* Working with Numbers (int, double, num) and rounding
* String manipulation and special characters
* Type conversion between different data types
* Collections (Lists, Maps, Sets) and their operations
* The `var` keyword and type inference
* Runtime type checking
* Static vs Dynamic typing in Dart

**Prerequisites:**
* Basic understanding of programming concepts
* Familiarity with Dart syntax (from previous tutorials)

Positive
: This tutorial provides a comprehensive foundation for understanding all data types in Dart, which is essential for writing robust and efficient code!

## Understanding Data Types
Duration: 0:04:00

Data types help you categorize all the different types of data you use in your code. For example, numbers, texts, symbols, etc. The data type specifies what type of value will be stored by the variable. Each variable has its data type.

### What are Data Types?

Data types are categories that define what kind of data a variable can hold. They help the compiler understand how to store and manipulate the data efficiently.

### Built-In Data Types in Dart

Dart supports the following built-in data types:

1. **Numbers** - int, double, num
2. **Strings** - String
3. **Booleans** - bool
4. **Lists** - List
5. **Maps** - Map
6. **Sets** - Set
7. **Runes** - runes
8. **Null** - null

### Data Type Classification Table

| Data Type | Keyword          | Description                                            |
| --------- | ---------------- | ------------------------------------------------------ |
| Numbers   | int, double, num | It represents numeric values                           |
| Strings   | String           | It represents a sequence of characters                 |
| Booleans  | bool             | It represents Boolean values true and false            |
| Lists     | List             | It is an ordered group of items                        |
| Maps      | Map              | It represents a set of values as key-value pairs       |
| Sets      | Set              | It is an unordered list of unique values of same types |
| Runes     | runes            | It represents Unicode values of String                 |
| Null      | null             | It represents null value                               |

Positive
: Understanding data types is crucial for writing efficient and bug-free Dart code!

## Numbers in Dart
Duration: 0:05:00

When you need to store numeric values in Dart, you can use either `int` or `double`. Both `int` and `double` are subtypes of **num**. You can use `num` to store both `int` or `double` values.

### Number Types

* **int**: Integer values (whole numbers without decimal points)
* **double**: Floating-point values (numbers with decimal points)
* **num**: Can store both int and double values

### Working with Numbers

```dart
void main() {
// Declaring Variables  
int num1 = 100; // without decimal point.
double num2 = 130.2; // with decimal point.
num num3 = 50;
num  num4 = 50.4;  

// For Sum   
num sum = num1 + num2 + num3 + num4;
   
// Printing Info   
print("Num 1 is $num1");
print("Num 2 is $num2");  
print("Num 3 is $num3");  
print("Num 4 is $num4");  
print("Sum is $sum");  
   
}
```

**Output:**
```
Num 1 is 100
Num 2 is 130.2
Num 3 is 50
Num 4 is 50.4
Sum is 330.59999999999997
```

### Rounding Double Values

The `.toStringAsFixed(2)` method is used to round double values to a specific number of decimal places:

```dart
void main() {
// Declaring Variables
double price = 1130.2232323233233; // valid.
print(price.toStringAsFixed(2));
}
```

**Output:**
```
1130.22
```

You can round to any decimal places by changing the number in `toStringAsFixed()`:
* `toStringAsFixed(2)` - 2 decimal places
* `toStringAsFixed(3)` - 3 decimal places
* `toStringAsFixed(0)` - whole number

Positive
: The `num` type is very flexible and can handle both integers and floating-point numbers!

## Strings in Dart
Duration: 0:06:00

String helps you to store text data. You can store values like "I love dart", "New York 2140" in String. You can use single or double quotes to store string in Dart.

### Basic String Usage

```dart
void main() {
// Declaring Values     
String schoolName = "Diamond School";
String address = "New York 2140";   

// Printing Values
print("School name is $schoolName and address is $address");   
}
```

**Output:**
```
School name is Diamond School and address is New York 2140
```

### Multi-Line Strings

If you want to create a multi-line String in Dart, you can use triple quotes with either single or double quotation marks:

```dart
void main() {
// Multi Line Using Single Quotes   
String multiLineText = '''
This is Multi Line Text
with 3 single quote
I am also writing here.
''';
   
// Multi Line Using Double Quotes   
String otherMultiLineText = """
This is Multi Line Text
with 3 double quote
I am also writing here.
""";
   
// Printing Information   
print("Multiline text is $multiLineText");
print("Other multiline text is $otherMultiLineText");
}
```

**Output:**
```
Multiline text is This is Multi Line Text
with 3 single quote
I am also writing here.

Other multiline text is This is Multi Line Text
with 3 double quote
I am also writing here.
```

### Special Characters in Strings

| Special Character | Work     |
| ----------------- | -------- |
| \n               | New Line |
| \t               | Tab      |

```dart
void main() {
   
// Using \n and \t   
print("I am from \nUS.");
print("I am from \tUS.");
}
```

**Output:**
```
I am from 
US.
I am from 	US.
```

### Raw Strings

You can also create raw strings in Dart. Special characters won't work here. You must write **r** after the equal sign:

```dart
void main() {
// Set price value
num price = 10;
String withoutRawString = "The value of price is \t $price"; // regular String
String withRawString =r"The value of price is \t $price"; // raw String

print("Without Raw: $withoutRawString"); // regular result
print("With Raw: $withRawString"); // with raw result

}
```

**Output:**
```
Without Raw: The value of price is 	 10
With Raw: The value of price is \t $price
```

Negative
: In raw strings, special characters like \n and \t are treated as literal text, not as escape sequences!

## Type Conversion in Dart
Duration: 0:05:00

In Dart, type conversion allows you to convert one data type to another type. For example, to convert String to int, int to String or String to bool, etc.

### Convert String to Int

You can convert String to int using `int.parse()` method:

```dart
void main() {
String strvalue = "1";
print("Type of strvalue is ${strvalue.runtimeType}");   
int intvalue = int.parse(strvalue);
print("Value of intvalue is $intvalue");
// this will print data type
print("Type of intvalue is ${intvalue.runtimeType}");
}
```

**Output:**
```
Type of strvalue is String
Value of intvalue is 1
Type of intvalue is int
```

### Convert String to Double

You can convert String to double using `double.parse()` method:

```dart
void main() {
String strvalue = "1.1";
print("Type of strvalue is ${strvalue.runtimeType}");
double doublevalue = double.parse(strvalue);
print("Value of doublevalue is $doublevalue");
// this will print data type
print("Type of doublevalue is ${doublevalue.runtimeType}");
}
```

**Output:**
```
Type of strvalue is String
Value of doublevalue is 1.1
Type of doublevalue is double
```

### Convert Int to String

You can convert int to String using the `toString()` method:

```dart
void main() {
int one = 1;
print("Type of one is ${one.runtimeType}");
String oneInString = one.toString(); 
print("Value of oneInString is $oneInString");
// this will print data type
print("Type of oneInString is ${oneInString.runtimeType}");
}
```

**Output:**
```
Type of one is int
Value of oneInString is 1
Type of oneInString is String
```

### Convert Double to Int

You can convert double to int using the `toInt()` method:

```dart
void main() {
double num1 = 10.01;
int num2 = num1.toInt();
print("The value of num1 is $num1. Its type is ${num1.runtimeType}");
print("The value of num2 is $num2. Its type is ${num2.runtimeType}");
}
```

**Output:**
```
The value of num1 is 10.01. Its type is double
The value of num2 is 10. Its type is int
```

Positive
: Type conversion is essential when working with user input, which is always received as strings!

## Booleans in Dart
Duration: 0:03:00

In Dart, boolean holds either true or false value. You can write the **bool** keyword to define the boolean data type. You can use boolean if the answer is true or false.

### When to Use Booleans

Consider the answer to the following questions:
* Are you married?
* Is the door open?
* Does a cat fly?
* Is the traffic light green?
* Are you older than your father?

**These all are yes/no questions. It's a good idea to store them in boolean.**

### Boolean Example

```dart
void main() {
bool isMarried = true;
print("Married Status: $isMarried");
}
```

**Output:**
```
Married Status: true
```

### Boolean Operations

```dart
void main() {
bool isStudent = true;
bool isWorking = false;
bool isAdult = true;

// Logical operations
bool canDrive = isAdult && !isStudent;
bool isBusy = isStudent || isWorking;

print("Can drive: $canDrive");
print("Is busy: $isBusy");
}
```

**Output:**
```
Can drive: false
Is busy: true
```

Positive
: Booleans are perfect for representing binary states and conditions in your programs!

## Lists in Dart
Duration: 0:04:00

The list holds multiple values in a single variable. It is also called arrays. If you want to store multiple values without creating multiple variables, you can use a list.

### Creating and Using Lists

```dart
void main() {
List<String> names = ["Raj", "John", "Max"];
print("Value of names is $names");
print("Value of names[0] is ${names[0]}"); // index 0
print("Value of names[1] is ${names[1]}"); // index 1
print("Value of names[2] is ${names[2]}"); // index 2

// Finding Length of List 
int length = names.length;  
print("The Length of names is $length");
}
```

**Output:**
```
Value of names is [Raj, John, Max]
Value of names[0] is Raj
Value of names[1] is John
Value of names[2] is Max
The Length of names is 3
```

### List Operations

```dart
void main() {
List<int> numbers = [1, 2, 3, 4, 5];
print("Original list: $numbers");

// Adding elements
numbers.add(6);
print("After adding 6: $numbers");

// Removing elements
numbers.remove(3);
print("After removing 3: $numbers");

// Accessing elements
print("First element: ${numbers[0]}");
print("Last element: ${numbers[numbers.length - 1]}");
}
```

**Output:**
```
Original list: [1, 2, 3, 4, 5]
After adding 6: [1, 2, 3, 4, 5, 6]
After removing 3: [1, 2, 4, 5, 6]
First element: 1
Last element: 6
```

Negative
: List index always starts with 0. Here names[0] is Raj, names[1] is John and names[2] is Max.

## Sets in Dart
Duration: 0:03:00

An unordered collection of unique items is called set in Dart. You can store unique data in sets.

### Creating and Using Sets

```dart
void main() {
Set<String> weekday = {"Sun", "Mon", "Tue", "Wed", "Thu", "Fri", "Sat"};
print(weekday);
}
```

**Output:**
```
{Sun, Mon, Tue, Wed, Thu, Fri, Sat}
```

### Set Operations

```dart
void main() {
Set<int> numbers = {1, 2, 3, 4, 5};
Set<int> moreNumbers = {4, 5, 6, 7, 8};

print("Original set: $numbers");

// Adding elements
numbers.add(6);
print("After adding 6: $numbers");

// Union of sets
Set<int> union = numbers.union(moreNumbers);
print("Union: $union");

// Intersection of sets
Set<int> intersection = numbers.intersection(moreNumbers);
print("Intersection: $intersection");
}
```

**Output:**
```
Original set: {1, 2, 3, 4, 5}
After adding 6: {1, 2, 3, 4, 5, 6}
Union: {1, 2, 3, 4, 5, 6, 7, 8}
Intersection: {4, 5, 6}
```

Positive
: Set doesn't print duplicate items - each value can only appear once in a set!

## Maps in Dart
Duration: 0:04:00

In Dart, a map is an object where you can store data in key-value pairs. Each key occurs only once, but you can use same value multiple times.

### Creating and Using Maps

```dart
void main() {
Map<String, String> myDetails = {
   'name': 'John Doe',
   'address': 'USA',
   'fathername': 'Soe Doe'
};
// displaying the output
print(myDetails['name']);
}
```

**Output:**
```
John Doe
```

### Map Operations

```dart
void main() {
Map<String, dynamic> person = {
  'name': 'Alice',
  'age': 25,
  'city': 'New York',
  'isStudent': true
};

print("Person details: $person");
print("Name: ${person['name']}");
print("Age: ${person['age']}");

// Adding new key-value pair
person['email'] = 'alice@example.com';
print("After adding email: $person");

// Checking if key exists
print("Has email: ${person.containsKey('email')}");
print("Has phone: ${person.containsKey('phone')}");
}
```

**Output:**
```
Person details: {name: Alice, age: 25, city: New York, isStudent: true}
Name: Alice
Age: 25
After adding email: {name: Alice, age: 25, city: New York, isStudent: true, email: alice@example.com}
Has email: true
Has phone: false
```

Positive
: Maps are perfect for storing structured data like user profiles, configuration settings, or any key-value relationships!

## The Var Keyword in Dart
Duration: 0:03:00

In Dart, **var** automatically finds a data type. In simple terms, var says if you don't want to specify a data type, I will find a data type for you.

### Using Var for Type Inference

```dart
void main(){
var name = "John Doe"; // String
var age = 20; // int
var height = 5.9; // double
var isStudent = true; // bool

print(name);
print(age);
print(height);
print(isStudent);
}
```

**Output:**
```
John Doe
20
5.9
true
```

### Var vs Explicit Types

```dart
void main() {
// Using var (type inference)
var name = "John";
var age = 25;
var salary = 50000.50;

// Using explicit types
String explicitName = "John";
int explicitAge = 25;
double explicitSalary = 50000.50;

print("Using var:");
print("Name: $name (${name.runtimeType})");
print("Age: $age (${age.runtimeType})");
print("Salary: $salary (${salary.runtimeType})");

print("\nUsing explicit types:");
print("Name: $explicitName (${explicitName.runtimeType})");
print("Age: $explicitAge (${explicitAge.runtimeType})");
print("Salary: $explicitSalary (${explicitSalary.runtimeType})");
}
```

**Output:**
```
Using var:
Name: John (String)
Age: 25 (int)
Salary: 50000.5 (double)

Using explicit types:
Name: John (String)
Age: 25 (int)
Salary: 50000.5 (double)
```

Positive
: The `var` keyword is convenient for quick prototyping, but explicit types make your code more readable and self-documenting!

## Runes in Dart
Duration: 0:02:00

With runes, you can find Unicode values of String. The Unicode value of **a** is **97**, so runes give 97 as output.

### Using Runes

```dart
void main() {
String value = "a";
print(value.runes);
}
```

**Output:**
```
(97)
```

### Runes with Multiple Characters

```dart
void main() {
String text = "Hello";
print("Text: $text");
print("Runes: ${text.runes}");

// Accessing individual rune values
for (int rune in text.runes) {
  print("Character: ${String.fromCharCode(rune)}, Unicode: $rune");
}
}
```

**Output:**
```
Text: Hello
Runes: (72, 101, 108, 108, 111)
Character: H, Unicode: 72
Character: e, Unicode: 101
Character: l, Unicode: 108
Character: l, Unicode: 108
Character: o, Unicode: 111
```

Negative
: Runes are mainly used for advanced string processing and Unicode handling!

## Runtime Type Checking
Duration: 0:03:00

You can check runtime type in Dart with `.runtimeType` after the variable name.

### Checking Runtime Types

```dart
void main() { 
   var a = 10;
   print(a.runtimeType); 
   print(a is int); // true
}
```

**Output:**
```
int
true
```

### Comprehensive Type Checking

```dart
void main() {
var name = "John";
var age = 25;
var height = 5.9;
var isStudent = true;
var numbers = [1, 2, 3];

print("Type checking examples:");
print("name (${name.runtimeType}): ${name is String}");
print("age (${age.runtimeType}): ${age is int}");
print("height (${height.runtimeType}): ${height is double}");
print("isStudent (${isStudent.runtimeType}): ${isStudent is bool}");
print("numbers (${numbers.runtimeType}): ${numbers is List}");
}
```

**Output:**
```
Type checking examples:
name (String): true
age (int): true
height (double): true
isStudent (bool): true
numbers (List<int>): true
```

Positive
: Runtime type checking is useful for debugging and ensuring your variables have the expected types!

## Static vs Dynamic Typing
Duration: 0:04:00

You may have heard of the **statically-typed** language. It means the data type of variables is known at compile time. Similarly, **dynamically-typed** language means data types of variables are known at run time. Dart supports dynamic and static types, so it is called optionally-typed language.

### Statically Typed

A language is statically typed if the data type of variables is known at compile time. Its main advantage is that the compiler can quickly check the issues and detect bugs.

```dart
void main() { 
   var myVariable = 50; // You can also use int instead of var
   myVariable = "Hello"; // this will give error
   print(myVariable);
}
```

**Output:**
```
Error:
A value of type 'String' can't be assigned to a variable of type 'int'.
```

### Dynamically Typed Example

A language is dynamically typed if the data type of variables is known at run time.

```dart
void main() { 
   dynamic myVariable = 50;
   myVariable = "Hello";
   print(myVariable);
}
```

**Output:**
```
Hello
```

### Comparison Example

```dart
void main() {
// Static typing (recommended)
int staticNumber = 42;
String staticText = "Hello";

// Dynamic typing (use sparingly)
dynamic dynamicValue = 42;
dynamicValue = "Hello";
dynamicValue = true;

print("Static number: $staticNumber (${staticNumber.runtimeType})");
print("Static text: $staticText (${staticText.runtimeType})");
print("Dynamic value: $dynamicValue (${dynamicValue.runtimeType})");
}
```

**Output:**
```
Static number: 42 (int)
Static text: Hello (String)
Dynamic value: true (bool)
```

Negative
: Using static type helps you to prevent writing silly mistakes in code. It's a good habit to use static type in Dart.

Positive
: Static typing provides better performance and catches errors at compile time!

## Practice Exercise
Duration: 0:05:00

Now it's time to practice what you've learned about data types in Dart!

### Exercise: Student Management System

Create a comprehensive Dart program that demonstrates the use of all data types we've learned.

**Requirements:**
1. Create variables of all basic data types (int, double, String, bool)
2. Create a List of student names
3. Create a Map to store student details
4. Create a Set of unique course codes
5. Perform type conversions
6. Use var keyword for some variables
7. Check runtime types
8. Display all information in a formatted way

### Sample Solution

```dart
void main() {
  // Basic data types
  int studentId = 1001;
  double gpa = 3.85;
  String studentName = "Alice Johnson";
  bool isEnrolled = true;
  
  // List of courses
  List<String> courses = ["Dart Programming", "Flutter Development", "Web Development"];
  
  // Map for student details
  Map<String, dynamic> studentDetails = {
    'id': studentId,
    'name': studentName,
    'gpa': gpa,
    'enrolled': isEnrolled,
    'department': 'Computer Science'
  };
  
  // Set of unique course codes
  Set<String> courseCodes = {"CS101", "CS102", "CS103", "CS104"};
  
  // Using var for type inference
  var currentSemester = "Fall 2024";
  var totalCredits = 120;
  
  // Type conversion example
  String gpaString = gpa.toString();
  double studentIdDouble = studentId.toDouble();
  
  // Display information
  print("=== Student Information ===");
  print("Student ID: $studentId (${studentId.runtimeType})");
  print("Name: $studentName (${studentName.runtimeType})");
  print("GPA: $gpa (${gpa.runtimeType})");
  print("Enrolled: $isEnrolled (${isEnrolled.runtimeType})");
  
  print("\n=== Courses ===");
  print("Courses: $courses (${courses.runtimeType})");
  print("Number of courses: ${courses.length}");
  
  print("\n=== Student Details Map ===");
  print("Details: $studentDetails (${studentDetails.runtimeType})");
  print("Department: ${studentDetails['department']}");
  
  print("\n=== Course Codes ===");
  print("Course codes: $courseCodes (${courseCodes.runtimeType})");
  
  print("\n=== Var Examples ===");
  print("Current semester: $currentSemester (${currentSemester.runtimeType})");
  print("Total credits: $totalCredits (${totalCredits.runtimeType})");
  
  print("\n=== Type Conversions ===");
  print("GPA as string: $gpaString (${gpaString.runtimeType})");
  print("Student ID as double: $studentIdDouble (${studentIdDouble.runtimeType})");
}
```

**Expected Output:**
```
=== Student Information ===
Student ID: 1001 (int)
Name: Alice Johnson (String)
GPA: 3.85 (double)
Enrolled: true (bool)

=== Courses ===
Courses: [Dart Programming, Flutter Development, Web Development] (List<String>)
Number of courses: 3

=== Student Details Map ===
Details: {id: 1001, name: Alice Johnson, gpa: 3.85, enrolled: true, department: Computer Science} (Map<String, dynamic>)
Department: Computer Science

=== Course Codes ===
Course codes: {CS101, CS102, CS103, CS104} (Set<String>)

=== Var Examples ===
Current semester: Fall 2024 (String)
Total credits: 120 (int)

=== Type Conversions ===
GPA as string: 3.85 (String)
Student ID as double: 1001.0 (double)
```

Negative
: Try to solve this exercise on your own before looking at the solution!

Positive
: This exercise covers all the data types we've learned and shows how they work together!

## Common Mistakes and Best Practices
Duration: 0:03:00

Let's look at some common mistakes when working with data types and best practices to avoid them.

### Common Data Type Mistakes

1. **Type Mismatch Errors**
   ```dart
   // ❌ Wrong
   int age = "25"; // Error: String can't be assigned to int
   
   // ✅ Correct
   int age = 25;
   // or
   int age = int.parse("25");
   ```

2. **Forgetting Type Conversion**
   ```dart
   // ❌ Wrong
   String result = 10 + 20; // Error: int can't be assigned to String
   
   // ✅ Correct
   String result = (10 + 20).toString();
   ```

3. **Incorrect List Access**
   ```dart
   // ❌ Wrong - accessing non-existent index
   List<String> names = ["John", "Jane"];
   print(names[2]); // Error: Index out of range
   
   // ✅ Correct
   if (names.length > 2) {
     print(names[2]);
   }
   ```

4. **Map Key Access**
   ```dart
   // ❌ Wrong - accessing non-existent key
   Map<String, String> person = {"name": "John"};
   print(person["age"]); // Returns null
   
   // ✅ Correct
   print(person["age"] ?? "Age not specified");
   ```

### Best Practices

1. **Use Explicit Types for Clarity**
   ```dart
   // ✅ Good
   String name = "John";
   int age = 25;
   
   // ❌ Less clear
   var name = "John";
   var age = 25;
   ```

2. **Handle Type Conversions Safely**
   ```dart
   // ✅ Safe conversion
   String numberString = "123";
   int? number = int.tryParse(numberString);
   if (number != null) {
     print("Number: $number");
   } else {
     print("Invalid number");
   }
   ```

3. **Use Appropriate Data Structures**
   ```dart
   // ✅ Use Set for unique values
   Set<String> uniqueNames = {"John", "Jane", "John"}; // Only one "John"
   
   // ✅ Use Map for key-value pairs
   Map<String, int> scores = {"John": 85, "Jane": 92};
   ```

Positive
: Following these best practices will help you write more robust and maintainable Dart code!

## Next Steps
Duration: 0:02:00

Congratulations! You've completed the comprehensive Data Types in Dart Tutorial. Here's what you've accomplished:

### What You've Learned

* ✅ Understanding of all built-in data types in Dart
* ✅ Working with Numbers (int, double, num) and rounding
* ✅ String manipulation and special characters
* ✅ Type conversion between different data types
* ✅ Collections (Lists, Maps, Sets) and their operations
* ✅ The `var` keyword and type inference
* ✅ Runtime type checking
* ✅ Static vs Dynamic typing in Dart
* ✅ Best practices and common mistakes

### Continue Your Learning Journey

To expand your Dart knowledge, consider learning about:

* **Operators in Dart** - How to perform operations on different data types
* **Control Flow** - Using data types in conditions and loops
* **Functions** - Working with data types as parameters and return values
* **Null Safety** - Dart's null safety features
* **Generics** - Creating type-safe collections
* **Classes and Objects** - Creating custom data types

### Resources

* [Official Dart Documentation](https://dart.dev/guides)
* [Dart Language Tour](https://dart.dev/guides/language/language-tour)
* [Dart Tutorial Website](https://dart-tutorial.com)
* [DartPad](https://dartpad.dev) - Online Dart editor

### Final Challenge

Create a simple inventory management system that:
* Uses different data types to store product information
* Implements a List to store multiple products
* Uses a Map to store product details
* Performs calculations with numeric data types
* Includes type conversions where necessary
* Displays formatted output

Positive
: You now have a solid understanding of all data types in Dart and are ready to build complex applications!

Negative
: Remember to always choose the appropriate data type for your specific use case and handle type conversions safely! 