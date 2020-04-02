# Functions
## print
```php
print(...items)
```
Prints the string representation of given items to standard output.

#### Example
```php
print("a"); 
print("b"); 
print("c");

# Output:
# abc
```

## println
```php
println(...items)
```
The same as `print(...)` however ends each line new line character (`\n`).

#### Example
```php
println("a"); 
println("b"); 
println("c");

# Output:
# a
# b
# c
```

## read
```php
read(prompt: string = "")
```
Reads an input from user as a string. The optional parameter is the prompt displayed on the standard output.

#### Example
```php
name = read("Provide your name: ");
println("Hello, " + name + "!");

# Output:
# Provide your name: [Bartek]
# Hello, Bartek!
```