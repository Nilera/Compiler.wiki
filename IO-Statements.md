# I/O Statements
Source files:
* entity/Function.py
* entity/Statement.py

## Write
Writes information to standard output. Supports `int`, `boolean`, `char`, `char[]` types.

```java
write(5 + 3);
write("Test");
```

## Read
Reads infromation from standart input to variable or [string](https://github.com/Nilera/Compiler/wiki/String).
```java
char[] str = new char[100];
read(str);
```