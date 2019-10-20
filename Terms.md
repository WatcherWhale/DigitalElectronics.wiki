# Terms
## From programming
### If, else and else if (elsif)

An **if** statement is something to check is a given condition is true or not (false).

An **else** statement is called when the condition of the if statement is false.

An **if else (elsif)** statement is checking a condition after a previous condition is proven false.

**Examples:**

vhdl:
```vhdl
if Condition1
then
    -- Do something if condition1 is proven to be true
elsif Condition2
then
    -- Do something if condition1 is proven false and condition2 is prove true
else
    -- Do something if both condition1 and condition2 are proven false
end if;
```
java:
```java
if(Condition1)
{
    // Do something if condition1 is proven to be true
}
else if(Condtion2)
{
    // Do something if condition1 is proven false and condition2 is prove true
}
else
{
    // Do something if both condition1 and condition2 are proven false
}
```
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
    // Do something 100 times
}
```

### while loop
A while loop is a loop that continues until a certain condition is met (or actually is not met).

**Examples:**

vhdl:
```vhdl
while Condition
loop
    -- Do something until the condition is proven true
end loop;
```
java:
```java
while(Condition)
{
    // Do something until the condition is proven false
}
```
## From vhdl
### Ports
These are inputs and outputs for the current component. These can be set from a parent component(component containing the current component) (inputs) or the current component (outputs).

```vhdl
component AComponent
Port (
    Input: in integer;
    Output: out integer);
end component;
```

## Generics
These are inputs for the component but can only be set one time before compilation (before writing a bit stream).
Generics must also always get a default value.
```vhdl
component AComponent
Generic(
    Generic1: integer := 123;
    Generic2: integer := 456);
Port (
    Input: in integer;
    Output: out integer);
end component;
```

### Generate statements
Generate statements are operations to quickly generate a bunch of the same components with different generic values.

These are implemented using a for loop and their port maps use array signals.

```vhdl
generateAComponents: for I in 10 downto 0 generate
    aComponentGen : AComponent
        Generic map (Generic1 => 321, Generic3 => 654)
        Port map (Input => InputArray(I), Output => OutputArray(I));
end generate;
```

