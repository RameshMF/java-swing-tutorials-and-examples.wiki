(Description 2 to 5 line ) This example demonstrates how to iterate over an ArrayList and push each element into Stack.

# Java Convert ArrayList to Stack Example
```java
import java.util.ArrayList;
import java.util.List;
import java.util.Stack;

/**
 * Class demonstrates the usage of Stack class methods with examples
 * 
 * @author sourcecodeexamples.net
 *
 */
public class ListToStackExample {

    public static void main(String[] args) {
        convertListToStack();
    }

    private static void convertListToStack() {
        Stack < String > stack = new Stack < > ();
        List < String > list = new ArrayList < > ();
        list.add("Java");
        list.add("JEE");
        list.add("C");
        list.add("C++");
        list.add("Spring");
        list.add("Hibernate");
        System.out.println("Non-Empty stack addAll Operation : " + stack.addAll(list));
        System.out.println("Non-Empty stack : " + stack);
    }
}
```
# Reference
https://www.javaguides.net/2019/06/java-stack-push-method-example.html
