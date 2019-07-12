This Java example demonstrates the usage of java.lang.ArithmeticException class with an example.

The ArithmeticException has thrown when an exceptional arithmetic condition has occurred. For example, an integer "divide by zero" throws an instance of this class. ArithmeticException objects may be constructed by the virtual machine as if suppression were disabled and/or the stack trace was not writable.

# Java ArithmeticException Example
```java
package com.javaguides.corejava;

public class ArithmeticExceptionExample {

    public static void main(String[] args) {
        try {
            int result = 30 / 0; // Trying to divide by zero
        } catch (ArithmeticException e) {
            System.err.println("ArithmeticException caught!");
            e.printStackTrace();
        }
    }
}
```
# Output
```
ArithmeticException caught!
java.lang.ArithmeticException: / by zero
	at com.javaguides.corejava.ArithmeticExceptionExample.main(ArithmeticExceptionExample.java:7)
```
