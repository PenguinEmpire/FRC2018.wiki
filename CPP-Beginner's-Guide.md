# CPP Super Basic Beginner's Guide

This guide serves to explain basic syntax. It will not cover more meta-topics (such as compiling and selecting a development environment) and is merely about how to write the code and understand it.

## Basics

### Variables

Variables are the most basic "thing" in programming. A variable can store values of its type. Some types are numerical (`int`, `float`, `double`, `long`) and some are not (`string`, `bool`, `char`).

Int, short for integer, stores a whole number. Long can store larger numbers. Float can store decimal places, and double is a larger float. Char stores a single character, such as 'a' or 'b', and a string is a list of chars arranged to make a word (such as "abc" or "this is a string"). Bool, short for boolean is always true or false.

#### Declaration and Assignment

Variables must be both _declared_ and _assigned_. Declaring a variable is simply saying it exists. This is done by first stating the type (seen above) and then naming it. Names must not start with a number, but can contain them anywhere else. Generally, when naming variables, they should be short but descriptive and conform to a style of your choice. **Remember that all statements must end with a ';'**

Here are a few examples:
```c++
int someInteger;
float someFloat;
bool someBoolean;
```

After declaring variables, they must be _assigned_ values on the same line or a new one (depending entirely upon your code style). This is done by using the assignment operator, '='. If declaration and assignment are on the same line, the formula is `<type> <name> = <value>;`. If they are on different lines, the assignment is simply `<name> = <value>;`.

Here are a few examples:
```c++
int someInteger = 0;
float someFloat;
bool someBoolean;

someFloat = 0.67;
someBoolean = true;
```

Whenever you want to set a variable to a new value, just use that assignment operator.

#### Arithmetic

Because many variables are numerical, there are some math operators that can be used to get new values and compute different things. You can use them with raw numbers or numbers stored as variables.

The most basic are as follows:

`+` - Addition

`-` - Subtraction

`*` - Multiplication

`/` - Division

Here is an example of them in use:
```c++
int one = 1;
int two = 2;
int three = 3;

int sum = one + two; // sum is assigned to be 3
int difference = three - one; // difference is assigned to be 2
int product = three * two; // product is assigned to be 6
float quotient = three / two; // quotient is assigned to be 1.5 - note how this is a float because of the decimal value
```

C++ has built in order of operations, so any multiplication or division will be performed before addition or subtraction. You can use parentheses to avoid this.
```c++
int ooo = 4 + 2 / 2; // 2 / 2 is calculated first, making this equal to 5.
int other = (4 + 2) / 2; // 4 + 2 is calculated first, making this equal 3.
```

##### Arithmetic Assignment

Sometimes you need to set a value to a permutation of itself. For this you can use the assignment operators `+=`, `-=`, `*=`, and `/=`.

Basically, the statement `someVar -= 12;` takes whatever value `someVar` is equal to, subtracts 12, and assigns the difference to `someVar`. Here's an example:
```c++
int value = 6;
value *= 6; // value = value * 6, which means value is 6 * 6, which makes it 36.
```

An even quicker method for incrementing or decrementing a number by 1 is `++`.
```c++
int i = 0;
i++; // Now i is equal to 1.
```