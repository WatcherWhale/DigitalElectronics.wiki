# Terms
## From programming
### Array
An array is a type that contains multiple elements of a specified type.

**Examples:**

vhdl:
```vhdl
type tIntArray is array(0 to 1) of integer;
signal intArray : tIntArray;
```
java:
```java
int[] intArray = new int[2];
```

In both examples we create an array with a length of 2 containing integers (..., -2, -1, 0, 1, 2, ...).

### For loop
A for loop is a operation that gets repeated a specific amount of times.

**Examples:**

vhdl:
```vhdl
for i in 0 to 99
loop
    -- Do something 100 times
end loop;
```
java:
```java
for(int i = 0; i < 100; i++)
{
    //Do something 100 times
}
```