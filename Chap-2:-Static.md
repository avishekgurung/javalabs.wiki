Static is a keyword in Java that can be used with blocks, methods, variables, inner classes, import, interface method (from Java 8). They basically represent entity in class level. Lets discuss them one at a time.

## Static Block
Static block is declared by a keyword static as follows:
`static {
}`
1. The main objective of a static block is to initialize static variables.
2. A class can have any number of static block.
3. If there are multiple static block then they are executed in the order in which they appear.
4. They are executed before the static method, i.e. even before the main method.
5. To access instance variables, we need to create an instance of a class.

Eg.

```
package basic._static;
public class StaticBlock {
  private static String name;
  private static int age;
  private String location = "Bangalore";

  static {
    name = "avishek";
    age = 28;
    StaticBlock staticBlock = new StaticBlock();
    System.out.println("Block 1 " + staticBlock.location);
  }

  static {
    age = 29;
    System.out.println("Block 2");
  }

  public static void main(String[] args) {
    System.out.println("Main");
    System.out.println(name);
    System.out.println(age);
  }

}
Block 1 Bangalore
Block 2
Main
avishek
29
```

## Static Method
Whenever we declare a method with a keyword 'static then its called a called static method. It is also called a class method.
1. Memory for static method are allocated a time of loading a class hence it does not depend on the instance of a class.
2. Static method can access static variables (and other static methods).
3. To access non-static variables or methods, we need to declare an instance of a class.
4. Static method can be accessed by using classname or object name.
5. Static method can be overloaded but it cannot be overrided.
6. Static method does not take part in dynamic polymorphism.

Eg.
```
public class StaticMethod {

  private static String name = "avishek";
  private int age = 29;

  private static void showName() {
    System.out.println(name);
  }

  private static void showAge() {
    System.out.println(new StaticMethod().age);
  }

  private static void showName(String name) {
    System.out.println(name + " " + StaticMethod.name);
  }

  public static void main(String[] args) {
    StaticMethod.showName();
    new StaticMethod().showAge();
    showName("Amar");
  }
}

Output:
Block 1 Bangalore
Block 2
Main
avishek
29
```

### Static variable
Whenever we declare a variable with a keyword 'static' then its called a static variable or class variable.
1. Memory for static variable are allocated at the time of loading the class itself so it does not depend upon an instance of a class.
2. Static variable can be accessed by class name or object name.
3. Only one copy of static variable is available across an application (or across any number of objects).
```
package basic._static;
class Person {
  public static String name = "Avishek";
  public int age;
}

public class StaticVariable {

  public static void main(String[] args) {
    System.out.println(Person.name);

    Person p1 = new Person();
    p1.age = 29;

    Person p2 = new Person();
    p2.age = 30;

    System.out.println(p1.age + " " + p1.name);
    System.out.println(p2.age + " " + p2.name);

    Person p3 = new Person();
    p3.age = 31;
    p3.name = "Samir";

    System.out.println(p3.age + " " + p3.name);
    System.out.println(p1.age + " " + p1.name);
  }
}

Output:
Avishek
29 Avishek
30 Avishek
31 Samir
29 Samir
```

### Static import
Static import is basically used whenever we want to access static methods or static variables without any use of Classname. It basically find its use when the usage of static method/variable is frequent and we do not want to use write Classname again and again.

Eg.
```
package basic._static;
public class Operations {

  public static float pie = 3.14f;

  public static int mulitply(int n, int m) {
    return m*n;
  }
}

//Another class
package basic._static;
import static basic._static.Operations;
public class StaticImport {

  public static void main(String[] args) {
    System.out.println(pie);
    System.out.println(mulitply(2,3));
  }
}
```

The **static inner class** and **interface static method** will be covered in Inner class and interface methods respectively.