# String
Source files:
* entity/Array.py
* entity/Scalar.py (string scalar)
* entity/Function.py (strcat)

Supports _C_-style string:

```java
char[] hello = "Hello!";
// or you can allocate memmory first
char[] hello2 = new char[100];
hello2 = "Hello!";
```

## Function
Cause string represented as char [array](https://github.com/Nilera/Compiler/Arrays) you can use the same functions as for array, but some of them have some changes:

### length
`int length(char[] string)`

Returns length of string.

```java
length("hello"); // 5
```

### strcat
`void strcat(char[] dist, char[] src)`

Concatenates strings.

```java
char[] str = "Hello, ";
strcat(str, "world!"); // str = "Hello, world!"
```