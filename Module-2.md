# Module-2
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





