# Variables
Source file:
* entity/Variable.py

## Global variables
You can declare variable out of function:

```java
int var1 = 5;
int var2 = 10;
int var3 = var1 + var2;

void main() {
  var3 = var2 - var1;
  // do smth
}
```

## Local variables
Also, you can declare variable in function block:

```java
int a = 3;

void main() {
  int a = 5;
  write(a); // 5
}
```