This Java example joins numbers with the StringJoiner class.

StringJoiner is used to construct a sequence of characters separated by a delimiter and optionally starting with a supplied prefix and ending with a supplied suffix.

# Joining Strings using StringJoiner Example
The example concatenates ten numbers and prints the final string to the console.

```java
import java.util.StringJoiner;

public class Java8StringJoinEx {

    public static void main(String[] args) {

        StringJoiner join = new StringJoiner(",");
        join.add("1");
        join.add("2");
        join.add("3");
        join.add("4");
        join.add("5");
        join.add("6");
        join.add("7");
        join.add("8");
        join.add("9");
        join.add("10");
        System.out.println(join);
    }
}
```
Output:
```
1,2,3,4,5,6,7,8,9,10
```

A new instance of the StringJoiner class is created. The comma character is used as a delimiter:

```java
StringJoiner join = new StringJoiner(",");
```
Ten values are added with the add() method:
```java
        join.add("1");
        join.add("2");
        join.add("3");
        join.add("4");
        join.add("5");
        join.add("6");
        join.add("7");
        join.add("8");
        join.add("9");
        join.add("10");
```

The StringJoiner is converted to a string and printed to the console:
```java
System.out.println(join);
```