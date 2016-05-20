#Arrays
Source files:
* entity/Array.py
* entity/Function.py (length, arraycopy)

In your program you can use arrays of [primitive types](https://github.com/Nilera/Compiler/wiki/Types):

```java
char[] a = new char[80];
int[][] b = new int[1][2];
```

You can use array not fixed-size only:
```java
int foo(int a) {
  int[] arr = new int[a];
  return 0;
}
```

Arrays support access to element by index:
```java
a[i] = 'c';
b[i][j] = 4;
b[j][i] = b[i][j];
```

## How to return an array?
As mentions in [function](https://github.com/Nilera/Compiler/wiki/Function) section is forbidden to return array from function. But arrays are passed to a function by reference! 

```java
int fun(int[] arr) {
  arr[0] = 4;
  return 0;
}

void main() {
  int[] a= new int[5];
  a[0] = 5;
  fun(a);
  write(a[0]); // 4
}
```

## Function
To simplify the use of arrays, you can use the following functions: 

### length
`int length(type[] array)`

Returns the length of an array.

```java
int[][] a = new int[20][30];
length(a[0]); // 30
```

### arraycopy
`void arraycopy(type[] src, int src_from, type[] dist, int dist_from, int length)`

Copies part of one array to another.

```java
int[] a = new int[20];
int[][] b = new int[10][5];
arraycopy(b[0], 0, a, 0, length(b[0]));
```

## Example
```java
void main() {
  int size = 0;
  read(size);
  int[] arr = new int[size];
  if (length(arr) == size) {
    write("true");
  } else {
    write("false");
  }
}
```