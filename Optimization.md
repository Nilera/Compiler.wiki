# Optimization
Source file:
* entity/Optimizable.py

## Optimization of 1st level
### Constant folding
#### Before optimization
```java
void main() {
    int a = 1 * 4 / 2 + 3 - 5;
}
```
#### After optimization
```java
void main() {
    int a = 0; // fold expression
}
```

### Constant propagation
#### Before optimization
```java
int a = 5;

void main() {
    write(a);
}
```
#### After optimization
```java
int a = 5;

void main() {
    write(5); // propagate a variable
}
```