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

## Function
To simplify the use of arrays, you can use the following functions: 

### length
`int length(array)`

Returns length of array.

```java
int[][] a = new int[20][30];
length(a); // 600
length(a[0]); // 30
```

### arraycopy
`void arraycopy(array[] src, int src_from, array[] dist, int dist_from, int length)`

Copies part of one array to another.

```java
int[] a = new int[20];
int[][] b = new int[10][5];
arraycopy(b[0], 0, a, 0, length(b[0]));
```