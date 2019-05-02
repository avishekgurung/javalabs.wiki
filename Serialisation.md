## Introduction
Lets first understand what does serialization and deserialization mean irrespective of a programming language. If we want to send a datastructure across a network, say a Binary Tree then how would send it? The main idea is to encode it and send it. In the destination, we will have to decode it.

Eg to send a tree across a network, I would send two strings 1. Inorder traversal and 2. Preorder traversal (since these two traversals are enough to create a tree). At the destination, I will create a tree from these two traversals. So my serialization logic is inorder and pre-order tree traversal. My deserialization logic is creation of tree from inorder and preorder strings.

The sending of data across network can be via HTTP protocols or simple file transfer as well in person. 

## Serialization in Java
In Java serialization basically involves writing an object in a file. In deserialization, we read an object from the file. Lets try a simple example:

A simple pojo class whose object we will serialize and deserialize.
```
	class Person implements Serializable{
	  private String name;
	  private int age;
	  private transient String address;
	  private static int count = 220;
	  public static final long serialVersionUID = 123L;

	  public Person(String name, int age, String address) {
	    this.name = name;
	    this.age = age;
	    this.address = address;
	  }

	  @Override
	  public String toString() {
	    return this.name + " " + this.age + " " + this.address + " " + count;
	  }
	}
```
	Serializing and Deserializing helper.
```
	public class Practice {

	  public static void main(String[] args) throws Exception{
	    String fileName = "/tmp/person.ser";
	    Person person = new Person("Avishek", 22, "Bangalore");
	    serialize(person, fileName);
	    deserialize(fileName);
	  }
	  
	  private static void serialize(Object object, String fileName) {

	    try (FileOutputStream fileOutputStream = new FileOutputStream(fileName);
	        ObjectOutputStream objectOutputStream = new ObjectOutputStream(fileOutputStream);) {
	        objectOutputStream.writeObject(object);
	        System.out.println("Object serialized successfully");
	    }
	    catch (Exception e) {
	      e.printStackTrace();
	    }
	  }

	  private static void deserialize(String fileName) {
	    try (FileInputStream fileInputStream = new FileInputStream(fileName);
	        ObjectInputStream objectInputStream = new ObjectInputStream(fileInputStream)) {
	      Person person = (Person) objectInputStream.readObject();
	      System.out.println(person);
	    }
	    catch (Exception e){
	      e.printStackTrace();
	    }
	  }
	}
```
This program will serialize and deserialize a given object.

## Points to Note
	
* Serialize Interface: Any class whose object can be serialized and deserialized has to implement a Serialize interface which is a marker interface. If the class uses another class then even this used class has to implement Serialize interface.

* Static and Transient members: Only instance member can be serialized. Static and transient members cannot be serialized. In the above example, address is an instance variable but if we do not want this variable to be serialized then we use a transient keyword.

* serialVersionUID: A class participating in serialization should set this variable. The prototype of this variable is ANY_ACCESS_SPECIFIER static final long. If a user does not set it then it will be set in runtime. While serializing and deserializing, the class must have the same value of serialVersionUID. If they have different value then a exception is thrown during deserialization. It is used for versioning of class.

* Constructor is not called during deserialization.
