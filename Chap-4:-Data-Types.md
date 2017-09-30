## DATA TYPES
Java has eight primitive data types and they are:

1. **byte** : 1 byte : -128 to 127
2. **short** : 2 bytes : -32768 to 32767
3. **char** : 2 bytes
4. **int** : 4 bytes : -2147483648 to 2147483647
5. **float** : 4 bytes
6. **double** : 8 bytes
7. **long** : 8 bytes
8. **boolean** : 1 bit : true or false

**NOTE**: Each data type has their corresponding Wrapper class.

## DATA TYPE CYCLE
The range of data type signifies a cycle. Lets take an example of byte data type which ranges from -128 to 127. This simply means that byte data type starts from -128 to 0 and from 0 to 127. And when it crosses 127, it will again go to -128 and keeps decreasing.

Eg.
```
    byte x = 127;
    byte y = 128;
```
The first line gives no error. But the second line gives an error. This is because 128 is out of range for byte as the maximum positive number a byte can store is 127. So we need to do type casting for this as follows:
` byte y = (byte) 128; //-128`

Likewise, if we take 129 then the answer will be -127 as it will keep on rotating on the cycle.

A simple algo to convert an int to byte would be as follows:
1. Modulo divide the given number by 256
2. If a remainder lies with 127 then the remainder is the answer.
3. Subtract 128 from the remainder to some value.
4. Subtract value from 128 to get the answer. (Dont forget to add negative sign).
```
package basic.datatype;
public class ByteCycle {
  public static void main(String[] args) {
    int number = 129;
    if(number > 256) {
      number = number % 256;
    }
    if(number <= 127) {
      System.out.println(number);
      return;
    }
    int val = number - 128;
    int ans = -(128 - val);
    System.out.println(ans);
  }
}
```

**For byte, short and char, if they are out of range or if any arithmetic operations are performed on them then the result will be an int, hence typecasting is necessary**

Eg 1.
```
    byte b = 1;
    byte c = 2;
    byte d = b + c;
```
The above program gives an error as `b + c` will result in an int which we are trying to accommodate in byte. So we need to do typecasting as follows:
```    
    byte b = 1;
    byte c = 2;
    byte d = (byte)(b + c); //3
```
The following code with missing parenthesis will also give an error:
```
    byte b = 1;
    byte c = 2;
    byte d = (byte)b + c;
```
This is because, we typecasted b to byte, but c has not been typecasted. So `byte b + int c` will again give us an int result which cannot be accommodated in byte.

Eg. 2
```
    char c = 'A';
    char d = 'B';
    int r = c + d;
    System.out.println(r); //131
```
The same logic is used.

Eg 3.
```
int a = 'A';
System.out.println(a); //65
```
This program runs without any error even though we are assigning a Character to an int.

Eg 4.
```
byte b = 1;
b = b + 1; //gives an error
```
But
```
byte b = 1;
b++; //gives an error
```
The first code gives an error because the right hand statement is byte + int which will result in int and we are trying to assign int to byte. But the second code works fine because here, the typecasting is done automatically.
So this could be one of a major differences between **short hand and long notation**.

## TYPECASTING
The process of converting one valid data type into another is called typecasting. There are two types of typecasting
1. **Implicit Typecasting**(Widening) : Converting lower datatype into higher datatype which is done automatically.
Eg:
```
byte b = 12;
int c = b; //no error
```

2. **Explicit Typecasting**(Narrowing): Converting higher datatype into lower datatype which has to be done manually and might involve loss of data.
```
float a = 12.34f;
int b = (int)a;
System.out.println(b); //12 and .34 is lost
```