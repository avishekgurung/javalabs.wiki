## Access Specifiers
Any variables or methods that are defined inside a class can be provided with four access specifiers and they are as follows:

1. **Private**: Whenever any variables or methods inside a class are declared with private access specifier, then these variables or methods will be available only within that class and cannot be accessed by any other class.

2. **Public**: Whenever any variables or methods inside a class are declared with public access specifier, then they can be accessed by any class in the application.

3. **Default**: Whenever any variables or methods inside a class are declared without any access specifier then they are considered to have a default access specifier (which is also called a package access specifier). These variables or methods will be accessed by all the classes of the same package but not by classes out the package.

4. **Protected**: Whenever any variables or methods inside a class are declared with protected access specifier, then these variables or methods can be accessed by all the classes of the same package and also by those classes outside the package which are the subclass of this class.

**NOTE** A class can be either public, final or abstract. Only inner class can be private.

## Identifiers
The user defined names give to a class, variable, package, methods etc are called identifiers. The rules for creating an identifier are as follows:

1. Can be a combination of letters, digits, underscore and dollar.
2. Can be of any length.
3. Cannot start with a digit.
4. Cannot be a keyword.
5. Is case-sensitive.

Eg. abc, a11, $12, ___, $_$, are all valid identifiers.

## Keywords
Keywords are those reserved words whose meaning is already known to a compiler. A programmer cannot change the meaning of a keyword. Java has 53 keywords.

**Null**, **true** and **false** are not keywords but they are **LITERALS**. Literals are values in Java. Literals are reserved words. So reserved words can be considered a set where literals and keywords are its sub-sets.

## Naming Conventions
1. **Package**: should be in lower case.
2. **Class or Interface** : should be in Upper Camel Case. Eg. JsonObject
3. **Method or Variable** : should be in Lower Camel Case. Eg. jsonObject
4. **Constant** : should be in Upper Case. Eg. MONTHS

## Files and Classes
1. A file can have any number of classes but by convention, we need to have one class in one file.
2. A file can have any number of classes but only one class can be public.
3. A file can have any number of classes but only one class can be public whose name is same as that of a file.

No matter how many classes we have in a file (and even if we do not have even one class as public), when compiled, it will always generate a byte code for all the classes. The execution of any byte code starts from `public static void main(String args[])` method. When any class is run, JVM looks for this method signature in the class file and only of this method is present then it will start executing.