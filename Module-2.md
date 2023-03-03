# Java Fundamentals:
## Declarations and Access Controls:
In Java, declarations are used to define variables, methods, and classes, while access controls are used to specify the level of visibility and accessibility of these entities.

There are four access control modifiers in Java:
* Public: When a variable, method, or class is declared as public, it can be accessed from any class in any package.
* Private: When a variable, method, or class is declared as private, it can only be accessed within the same class.
* Protected: When a variable, method, or class is declared as protected, it can be accessed within the same class, subclasses, and other classes in the same package.
* Default: When a variable, method, or class is declared without any access control modifier, it can be accessed within the same package.
```
public class Example {
    public int publicVariable;
    private int privateVariable;
    protected int protectedVariable;
    int defaultVariable;
    
    public void publicMethod() {
        // method implementation
    }
    
    private void privateMethod() {
        // method implementation
    }
    
    protected void protectedMethod() {
        // method implementation
    }
    
    void defaultMethod() {
        // method implementation
    }
}
```
## Declare Classes:
In Java, a class is declared using the class keyword, followed by the name of the class and a pair of curly braces that enclose the class body. Here's an example of a simple class declaration:
```
public class MyClass {
    // class variables
    private int myVar1;
    public String myVar2;
    
    // constructor
    public MyClass(int var1, String var2) {
        this.myVar1 = var1;
        this.myVar2 = var2;
    }
    
    // methods
    public int getMyVar1() {
        return this.myVar1;
    }
    
    public void setMyVar1(int var1) {
        this.myVar1 = var1;
    }
    
    public void doSomething() {
        // method implementation
    }
}
```
## Declare Interfaces
In Java, an interface is declared using the interface keyword, followed by the name of the interface and a pair of curly braces that enclose the interface body. Here's an example of a simple interface declaration:
```
public interface MyInterface {
    // constant variables
    public static final int MY_CONSTANT = 10;
    
    // abstract methods
    public void doSomething();
    public int getSomething();
}
```
## Declare Class Members
* Class members are the fields and method declared inside the class.
* A class can have any or unlimlited number of methods defined inside it.
```
public class Bicycle {
        
    private int cadence;
    private int gear;
    private int speed;

    public int getCadence() {
        return cadence;
    }
        
    public void setCadence(int newValue) {
        cadence = newValue;
    }
}
```
## Constructors:
In Java, constructors are special methods that are used to initialize the objects of a class. Constructors have the same name as the class and do not have any return type, not even void. When an object of a class is created using the new keyword, the constructor is called automatically to initialize the object.
```
public class MyClass {
    private int myVar;
    
    public MyClass(int var) {
        this.myVar = var;
    }
    
    public int getMyVar() {
        return this.myVar;
    }
}
```
## Deconstructors:
Deconstructors, also known as destructors, are not available in Java. In Java, the garbage collector automatically reclaims the memory used by objects that are no longer referenced by any part of the program. Therefore, there is no need for a destructor to explicitly release the memory used by an object.

However, Java does provide a finalize() method that can be used to perform some cleanup tasks before an object is garbage collected. The finalize() method is called by the garbage collector before reclaiming the memory used by the object.
```
public class MyClass {
    // constructor and other methods
    
    protected void finalize() throws Throwable {
        // cleanup code here
        super.finalize();
    }
}
```
## Access Modifiers:
The access modifiers in Java specifies the accessibility or scope of a field, method, constructor, or class. There are four types of Java access modifiers.

* Private: The access level of a private modifier is only within the class. It cannot be accessed from outside the class.
* Default: The access level of a default modifier is only within the package. It cannot be accessed from outside the package. If you do not specify any access level, it will be the default.
* Protected: The access level of a protected modifier is within the package and outside the package through child class. If you do not make the child class, it cannot be accessed from outside the package.
* Public: The access level of a public modifier is everywhere. It can be accessed from within the class, outside the class, within the package and outside the package.

## Initialization Blocks:
* Initialization blocks are executed whenever the class is initialized and before constructors are invoked.
* They are typically placed above the constructors within braces.
* It is not at all necessary to include them in your classes.
* Instance Initialization Blocks run every time a new instance is created.
* Initialization Blocks run in the order they appear in the program
* The Instance Initialization Block is invoked after the parent class constructor is invoked (i.e. after super() constructor call)

## Arrays:
Java array is an object which contains elements of a similar data type. Additionally, The elements of an array are stored in a contiguous memory location. It is a data structure where we store similar elements. We can store only a fixed set of elements in a Java array.
```
dataType[] arr; (or)  
dataType []arr; (or)  
dataType arr[];  
```
## Enums:
The Enum in Java is a data type which contains a fixed set of constants.The Java enum constants are static and final implicitly.Enums are used to create our own data type like classes. The enum data type (also known as Enumerated Data Type) is used to define an enum in Java. Unlike C/C++, enum in Java is more powerful. Here, we can define an enum either inside the class or outside the class.

* Enum improves type safety
* Enum can be easily used in switch
* Enum can be traversed
* Enum can have fields, constructors and methods
* Enum may implement many interfaces but cannot extend any class because it internally extends Enum class Syntax:
```
class EnumExample1{  
    public enum Season { WINTER, SPRING, SUMMER, FALL }  
    public static void main(String[] args) {    
       for (Season s : Season.values())  
            System.out.println(s);  
       }
}  
```
# OOPs:
## Encapsulation:
Encapsulation is one of the fundamental principles of object-oriented programming (OOP) and refers to the concept of hiding the internal details of an object from the outside world and providing access to it only through well-defined interfaces. In Java, encapsulation is achieved by using access modifiers to restrict access to the internal state and behavior of an object.

## Inheritance:
Inheritance is a fundamental concept in object-oriented programming (OOP) that allows one class to inherit properties and methods from another class. The class that inherits is called the subclass or derived class, and the class being inherited from is called the superclass or base class.

## Polymorphism
Polymorphism is a fundamental concept in object-oriented programming that refers to the ability of an object to take on multiple forms. It is a way of designing and organizing code so that objects of different classes can be used interchangeably.

There are two types of polymorphism: static and dynamic.
* Static polymorphism is also known as compile-time polymorphism, and it occurs when the compiler determines which function to call at compile time based on the type of arguments passed to the function.
* Dynamic polymorphism, on the other hand, is also known as run-time polymorphism. It occurs when the compiler cannot determine which function to call at compile time and instead delegates the decision to the program at run time. 

Polymorphism allows for code reuse, flexibility, and extensibility in object-oriented programming, and it is a key concept in creating modular, scalable software systems.

## Overloading:
It is also known as static/Compile-time polymorphism. This type of polymorphism is achieved by function overloading or operator overloading.

* But java doesn't support operator overloading.
* Method Overloading: When there are multiple functions with the same name but different parameters then these functions are said to be overloaded. Functions can be overloaded by changes in the number of arguments or/and a change in the type of arguments.
```
public int func1(int a, int b) {
    return (a+b);
}

public int func1(int a, int b, int c) {
    return (a+b+c);
}
```
## Overriding:
It is also known as Dynamic Method Dispatch/runtime polymorphism. It is a process in which a function call to the overridden method is resolved at Runtime. This type of polymorphism is achieved by Method Overriding. On the other hand, occurs when a derived class has a definition for one of the member functions of the base class. That base function is said to be overridden.
```
class Helper1{
    void print() {
        System.out.println("Parent print.");
    }
}

class A1 extends Helper1 {
    void print() {
        System.out.println("Overridden 1");
    }
}

class A2 extends Helper1 {
    void print() {
        System.out.println("Overrriden 2");
    } 
}

public class learningOver {
    public static void main(String[] args) {
        Helper1 a;
        a = new A1();
        a.print();
        a = new A2();
        a.print();
    }
}

```
# Operators:
## instanceOf:
The instanceof operator in Java is used to check whether an object is an instance of a particular class or not.
```
objectName instanceOf className;
```
## Conditional:
Conditional operators check the condition and decides the desired result on the basis of both conditions.

* Ternary operator The ternary operator (? :) consists of three operands. It is used to evaluate Boolean expressions. The operator decides which value will be assigned to the variable. It is the only conditional operator that accepts three operands. It can be used instead of the if-else statement. It makes the code much more easy, readable, and shorter. Syntax:
```
variable = (condition) ? expression1 : expression2  
```
## Logical Operators:
* Logical AND The operator is applied between two Boolean expressions. It is denoted by the two AND operators (&&). It returns true if and only if both expressions are true, else returns false. Syntax:condition1 && condition2
* Logical OR The operator is applied between two Boolean expressions. It is denoted by the two OR operator (||). It returns true if any of the expression is true, else returns false. Syntax: condition1 || condition2
* Logical NOT This is a unary operator and returns true when the condition under consideration is not satisfied or is a false condition. Basically, if the condition is false, the operation returns true and when the condition is true, the operation returns false.
```
!(condition)
```
## Arithmetic:
* The Java programming language supports various arithmetic operators for all floating-point and integer numbers. These operators are + (addition), - (subtraction), * (multiplication), / (division), and % (modulo).

