## Brief history
Java is a general purpose object oriented programming language. It was developed by a team called 'Green' of Sun Microsystem, which was headed by **James Gosling** in the year 1991. Initially, the programming language called **OAK** but it was later known that there was already another programming language by that name (called AWK) so it was called Java in the year 1995.

Java was designed to develop software for consumer electronic devices like TV, VCR, toasters etc but the emergence of World Wide Web in 1993 increased the potential of Java as it could be used to add interactivity to the web pages making the pages dynamic. The team also developed a browser called Hot Java.

## Development and Execution Step
There are five steps involved in writing a Java program and executing them successfully.
1. **Edit**: We write a simple java program in a file with .java extension (say Sample.java) in any editor of our choice. This is basically called a source code.
2. **Compile**: Now we give a command _javac Sample.java_ which checks the syntax and semantics of a program. It generates a byte code which is a .class file extension.
3. **Load**: After that we give a command __java Sample__ which loads the byte code (.class file) from the disc(secondary memory) to a primary memory.
4. **Verify**: The loaded class is now verified to see that the program does not violate any Java's security restrictions.
5. **Execute**: The loaded class is now executed line by line (one byte at a time by an interpreter) thus performing specified actions.

Hence, Java is both a compiled and interpreted language.

## Reasons for choosing Java
1. Open source
2. Platform independent

## Flavors of Java
1. **J2SE**: stands for Java 2 Standard Edition. It involves a core concept of Java.
2. **J2EE**: stands for Java 2 Enterprise Edition. Its used for building web applications like Jsp, Servlets etc.
3. **J2ME**: stands for Java 2 Mobile Edition. It is used for building applications that can be used in hand held devices like toaster, vcrs, cell phones etc.

## JDK
To develop any Java program, we need JDK (Java Development Kit). This means the compiler sits in JDK. When we give a command __javac__ in a shell and we get a response __command not found__ then JDK is not installed in the system.

## JRE
To run any Java program, we need JRE (Java Runtime Environment). This means the interpreter sits in JRE. When we give a command __java__ in a shell and we get a response __command not found__ then JRE is not installed in the system.

## JVM
JVM is a virtual machine that executes a byte code. Its a software that can be installed in standard operating system or hardwares. The presence of JVM allows us to execute a bytecode. JVM sits in JRE. JRE also contains different APIs. There are different JRE for different environments (like different OS etc) hence making Java platform independent.

JVM supports various programming languages like Javascript, Pascal, Python, Ruby etc. When the programs written in these languages are converted into byte then they can be executed by JVM.


