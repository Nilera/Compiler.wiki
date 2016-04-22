# Functions
Source files:
* entity/Function.py
* entity/Statement.py (function call)

Start point of every program is function `main`. But it's ok if your program does not have it.

```java
void main() {
  // do smth
}
```

All other functions should have return type, it can be one of [primitive type](https://github.com/Nilera/Compiler/wiki/Types). 

```java
int foo() {
  // do smth
  return 0; // do not forget to use return to finish function
}
```

Also you can pass argument to function. [Arrays](https://github.com/Nilera/Compiler/wiki/Arrays) is supported as function arguments too.
```java
boolean foo(int a, boolean b, char[] c) {
  // do smth
}
```

You cannot use the follow name as function name: _main_, _read_, _write_, _arraycopy_, _strcat_, _length_. Due to the fact that they are reserved names.