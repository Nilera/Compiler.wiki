# String
Source files:
* entity/Array.py
* entity/Scalar.py (string scalar)
* entity/Function.py (strcat)

Supports _C_-like string:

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

Returns the length of a string.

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

## Example

```java
boolean isPalindrome(char[] string) {
    int len = length(string);

    int start = 0;
    int end = len - 1;

    while (start != end && start + 1 != end) {
        if (string[start] != string[end]) {
            return false;
        }
        start = start + 1;
        end = end - 1;
    }
    return string[start] == string[end];
}

void main() {
    char[] pali = new char[256];
    read(pali);
    if (isPalindrome(pali)) {
        write("true");
    } else {
        write("false");
    }
}
```