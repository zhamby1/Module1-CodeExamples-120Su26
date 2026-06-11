# Notes For Module 1

These are notes about flowcharting and pseudocode for Module 1

## Variables

Variables - Store Data

The type of data they store is almost infinite. They can store numbers, text, images, audio, etc...

Variables that store numerical data can use all the mathematical symbols that you would use in a math class or calculator

- '+' - addition
- '-' - subtraction
- '*' - multiplication
- '/' - division

To make a variable, all you have to do is give it a name and a value

In the following example, we will use a variable name mynumber and set it's value to 6.

```
mynumber = 6

```

Once a value is stored, you can use it in other calculations. The following example takes two variables, and adds them together to store it in a third variable

```
first_number = 10
second_number = 20
total = first_number + second_number
```
In this case, total would now equal 30.

Variables can also hold text.  These variables are known as strings

```
name = "Zach"
```

String are always surrounded by quotation marks (""). Technically, you can also make numerical symbols strings

```
number = "40"
```

When this is done (aka you are working with text or strings), you cannot perfom typical math operations on them like with numerical data.

```
CANNOT DO

number1 = "10"
number2 = "20"
answer = number1 / number 2 #wrong
```
## General Rules for Naming Variables

1. Never start a variable name with a number 
2. There can be no spacing in between variable names (i.e. you cannot say my number = 6)
3. You often want your variable name to describe what the value is or to be used for.

## Inputs

Inputs are variables that are grabbed from the user (with a prompt) and stored in a variable

The following example would ask a user for their name and store it in a variable

```
input my_name
    or
my_name = input()
```

You can then take the input and use it in whatever way you want (output something or for calculations)

## Output

Output, in our case, displays something on screen.  You either would use an output action or a print action for this

```
output my_name
    or
print(my_name)
```