## Introduction
Java reflection gives us the ability to inspect and modify the run time behavior of an application. Using reflection we can inspect a Class, Interface, Enum etc and get their structures, methods, variables at run time even though the class is not available at compile time. This means that, for a class which is not available to us at compile time, for that same class we can get its method, variables, invoke the method, change the variable values at run time with Java Reflection.

Java reflection is hardly used in normal programming but are extensively used across frameworks because these frameworks will have no clue on user defined classes.

Java Reflection are not used in normal programming because it is hard to debug as the code is not found at compile time and also, Java Reflection can access private methods and variables of a Class and modify them.

java.lang.Class is the entry point of all reflection operations. Java has basically two types of objects
1. primitive objects (byte, short, char, int, float, double, long, boolean)
2. reference objects (Class, Interface, Enum, arrays etc)

For every **TYPE** of object, JVM creates an immutable instance(object) of java.lang.Class which provides different methods to access the properties of the object. In simple language, say we have a class called Person, now for this class, JVM will create an object of java.lang.Class. Through this object, we can invoke the methods of Person, access/change the variables of Person, get every details of Person. Remember, we are not considering Person's object. i.e. JVM does NOT create java.lang.Class object for every Person's object but it creates java.lang.Class for a class Person.

## INSPECTION
For a given class, there are three ways to get java.lang.Class and they are
1. static variable **class**
2. **getClass()** method
3. java.lang.class.**forName**("full path of class with class name")

For primitive data types and arrays, we can use the static variable 'class'. Wrapper classes provide another static variable TYPE to get the class.
```
package advance.reflection;

import java.lang.reflect.Array;
import java.lang.reflect.Field;
import java.lang.reflect.InvocationTargetException;
import java.lang.reflect.Method;
import java.util.Arrays;

/**
 * Created by avishek on 9/30/17.
 */

class Location {
  String street;
}

interface BaseInterface {
  public int interfaceInt = 1;

  void method1();

}

class BaseClass {
  public int baseInt = 1;

  Location location;


  private static void method2() {
    System.out.println("Method 2");
  }

  public static int method3() {
    System.out.println("Method 3");
    return 3;
  }

  private void method4() {
    System.out.println("Method 4");
  }

  public void method5() {
    System.out.println("Method 5");
  }
}

class Child extends BaseClass implements BaseInterface {

  public String name = "Sam";
  private int age = 13;


  public void method1() {
    System.out.println("Method 1");
  }

  @Override
  public void method5() {
    System.out.println("Method 5 overrided");
  }
}

public class Basic {

  public static void main(String[] args) throws ClassNotFoundException, NoSuchFieldException,
      IllegalAccessException{
    //One way to get java.lang.Class object for Child class
    Class<?> child = Child.class;

    //Another way to get java.lang.Class object for Child
    child = new Child().getClass();

    //Another way to get java.lang.Class object for Child
    child = Class.forName("advance.reflection.Child");

    //Canonical name is the name with which the class is imported
    System.out.println(child.getCanonicalName());

    //For primitive data types and Wrapper classes
    Class<?> bool = boolean.class;
    System.out.println(bool.getCanonicalName());

    Class<?> integer = Integer.TYPE;
    System.out.println(integer.getCanonicalName());

    //Name of the package
    System.out.println(child.getPackage());

    //Gives all the public methods
    Method[] publicMethods = child.getMethods();
    System.out.println(Arrays.toString(publicMethods));

    Field field = child.getField("name");
    System.out.println(field);
    Child obj = new Child();
    System.out.println(field.get(obj));
    field.set(obj, "Avishek");
    System.out.println(field.get(obj));

  }
}
```
So we see that, we get in and out of any class using Reflection. So in simple words, we can explain like this, say we created a new class called Person (remember, we are not talking about the object of Person). JVM will create an instance of java.lang.Class for this class called Person. Now this instance of java.lang.Class will contain all the information about Person. This is the simple and straight forward meaning. Now how this instance is used depends entirely upon developer(or framework).


Reference](https://www.journaldev.com/1789/java-reflection-example-tutorial)