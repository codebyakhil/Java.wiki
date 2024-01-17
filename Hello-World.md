## Java

Java is a versatile, object-oriented programming language and it is widely used for developing the mobile and web to enterprise applications. 
* It is platform independent and adheres to the WORA (Write Once, Read Anywhere) philosophy i.e., can run on different operating systems which has JVM in it.
* It follows the OOP paradigm, where everything is treated as an object with property and behaviors.
* It places a strong emphasis on security, provides bulit-in support for memory management, exception handling, garbage collection ...etc.

## public static void main(String[] args)

The public static void main(String[] args) method is the entry point for a Java program. It is the method that is executed when the program is run. Here's what you need to know about this method:

* The public keyword indicates that the method can be accessed from outside the class.
* The static keyword means that the method belongs to the class itself, rather than an instance of the class.
* The void keyword indicates that the method does not return a value.
* main is the name of the method.
* String[] args is the parameter that the method accepts. It is an array of strings that can be used to pass command-line arguments to the program. Although we can technically change the name of the args parameter to something else, it is a common convention in Java to use args. Many developers are familiar with this convention and using a different name may make your code less understandable to others.
* We can also change the order of public static void main   
```
class HelloWorld {
    static public void main(String[] args) {
        System.out.println("Hello, World!");
    }
}
```


## Note

1. What is the purpose of the main method in Java?  
The purpose of the main method in Java is to serve as the entry point for a Java program. It is the starting point from where the program execution begins. The main method in Java requires the parameter to be String[] args

2. What is the signature of the main method?  
The signature of the main method is public static void main(String[] args). It is a required method for the JVM to execute a Java program.

3. Can we have multiple main methods in a single class? If yes, how does the JVM determine which one to execute?  
Yes, we can have multiple main methods in a single class. However, only the main method with the signature public static void main(String[] args) will be executed by the JVM. Other main methods with different signatures will be treated as overloaded methods and can be called separately within the class.

4. What is the significance of the String[] args parameter in the main method?    
The String[] args parameter in the main method allows command-line arguments to be passed to the Java program when it is executed. These arguments are stored as an array of strings and can be accessed within the main method.

5. Explain the role of the System.out.println statement in the main method.    
The System.out.println statement is used to print the specified message to the console. In the given code, it prints the message "Hello, World!" to the console.

6. What happens if we remove the static keyword from the main method?  
If we remove the static keyword from the main method, the program will not compile. The main method needs to be declared as static so that it can be called without instantiating an object of the class.

7. How would you modify the code to print "Hello, YourName!" instead of "Hello, World!"?  
```
public class HelloWorld {
    public static void main(String[] args) {
        String name = "YourName";
        System.out.println("Hello, " + name + "!");
    }
}
```

8. Is it necessary to include the public modifier for the main method? Why or why not?  
It is not necessary to include the public modifier for the main method. The main method can have the public, private, or protected access modifiers. However, if the main method is not public, it cannot be accessed from outside the class and cannot be used as an entry point for the program.

9. Can the main method return a value? Why or why not?  
The main method does not return a value. Its return type is void. The program terminates when the main method finishes execution.

10. Explain the purpose of the public keyword in the class declaration.  
The public keyword in the class declaration allows the class to be accessed from other classes and packages. It means that the class is accessible to the outside world. In the given code, the class HelloWorld is declared as public, which means it can be accessed by other classes.
