SMNP language introduces 7 data types and `void` which is a _quasi-type_ because of its special meaning.
These types include:
* `int`
* `float`
* `bool`
* `string`
* `note`
* `list`
* `map`
All of them are well known from other popular programming languages, like Java etc and work in the same way.

## `int`
`int` is numeric data type and is suitable to signed integers, like -6, 0, 1, 14, 23164 etc.

Example:
```php
a = 1;
b = -15;

sum = a + b;    # Produces also an integer
println(sum);   # -14
```
### Properties
_none_

## `float`
`float` is numeric data type suitable for non-integer values, like: -3.4, 0.01, 3.14, 12.0043 etc.

Example:
```php
pi = 3.14;
r = 12.5;

area = pi*r**2;
println(area);   # 490.625
```

### Properties
_none_

## `bool`
`bool` data type allows you to perform basic Boolean logic
operations introducing two constant values: `true` and `false`.

Example:
```php
_2b = false;

println(_2b or not _2b); # true
```

### Properties
_none_

## `string`
`string` type is suitable to any sort of texts enabling you
to create string of any characters, including Unicode.
For now, strings can be delimited only with double quote (`"`).

Example:
```php
text = "Hello, world!";

println(text);   # Hello, world!
println(-text);  # !dlrow ,olleH
```
### Properties
* `length: int` - length of string: `"hello".length == 5`

## `note`
`note` is basic data type allowing you to compose music sheets.
It is a base music unit that represents a sound, i.e. its pitch and duration.

Note literal is written with the following syntax:
```
'@' PITCH [OCTAVE] [':' DURATION ['d']]

; where

PITCH := (c|d|e|f|g|a) [b|#] | h# | b
       | (C|D|E|F|G|A) [b|#] | H# | B
OCTAVE := 1-9
DURATION := /positive integer/
```

Duration number means the denominator (`n`) of fraction `1/n`, i.e.:

* `1` stands for whole note
* `2` stands for half note
* `4` stands for quarter note
* `8` stands for eighth note
* `16` stands for sixteenth note
* and so on

You can also put a `d` character after duration number to add a dot to note, like:
* `2d` stands for half note and quarter note (dotted half note)
* `4d` stands for quarter note and eighth note (dotted quarter note)
* `16d` stands for sixteenth note and thirty-second note (dotted sixteenth note)
* and so on

Default octave is 4 (1 Line) and default duration is 4 (quarter note).
Examples (note that pitch is case-insensitive):
* `@c` is quarter note with pitch c'
* `@F5:2` is half note with pitch f''
* `@g#3:4d` is dotted quarter note with pitch g♯
* `@Ab6:16` is sixteenth note with pitch a♭'''
* `@b2:1` is whole note with pitch B (H♭)
* `@C#1:32d` is dotted thirty-second note with pitch C♯,

**Note**: note literal syntax cannot include any whitespace character.

### Properties
* `pitch: string` - pitch of note: `@d#5:2d.pitch == "D#"`
* `octave: int` - octave of note: `@d#5:2d.octave == 5`
* `duration: map<string><int>` - duration of note as map with keys `numerator` and `denominator` that represents a fraction: `@d#5:2.duration.get("denominator") == 2`

## `list`
`list` is an ordered container able to store objects with different types.
List is created within square brackets (`[` and `]`) with items separated by comma (`,`).
Lists can be nested, which means they can contain another
lists that can contain yet another lists and so on.

Example:
```php
myList = [1, "hello", @Ab:2d, true, 14.0, [ "even", "other", "list!"], [], {}];
println(myList.size);            # 9
println([14].size);              # 1
println([].size);                # 0
println(myList.contains(1));     # true
println(myList.contains(2));     # false
```

Lists that contain only `note`, `int` and `map<string><>` values (`list<note, int, map<string><>>`) are commonly used as _staff_ - collection of notes (represented by `note`), rests (represented by `int`) and commands (represented by `map<string><>`) and can be played via one of available audio engines. Because of that, SMNP language introduces so-called _staff construction_ which allows user to easily type staff items, like notes and rests. 
_Staff construction_ begins with dollar-sign (`$`) which represents the clef at the beginning of real staff.
At the end of the staff there is double-pipe (`||`) sign placed. In contrast to regular lists, items aren't separated by comma, just by one whitespace at least. Items can be arbitrary split to small chunks called _measures_, that are delimited by pipe (`|`) sign. At the beginning of every _measure_, user can place _time signature_ which consists of two integers and slash character between them (i.e. `4/4`). From the _time signature_ on, all notes' and rests' durations in each measure must meet the _time signature_ and SMNP evaluator will throw exception if this condition is not meet.

**Note**: apart from the special syntax, _staff construction_ is evaluated to **regular lists**.

Example:
```php
x = $ @a    @g    @b  @a  @g  @a  @f:2 @d:2 2 | @c @d @f @g  @a   @f   @g:2 @g:2 2 |
      @a    @g    @b  @a  @g  @a  @f:2 @d:2 2 | @c @d @f @g  @f   @e   @d:2 @d:2 2 |
      @d5:2 @d5:2 @c5 @c5 @d5 @d5 @a:2 @a:2 2 | @f @g @a @c5 @a:2 @a:2 1           |
      @d5:2 @d5:2 @c5 @c5 @d5 @d5 @a:2 @a:2 2 | @f @g @a @f  @e:2 @d:2 2           ||;

# Staff constructions are nothing but lists
x = $ 4/4 @e @e @f @g | @g @f @e @d | @c @c @d @e | @e:4d @d:8 @d 4 ||;
y = [@e, @e, @f, @g, @g, @f, @e, @d, @c, @c, @d, @e, @e:4d, @d:8, @d, 4];

println(typeOf(x)); # list 
println(x == y);    # true
```

### Properties
* `size: int` - a number of elements in list

## `map`
`map` is unordered container able to store pairs key-value with different
types of both key and value.
Syntactically map is a set of key-value pairs comma-separated (`,`) and placed
between braces (`{` and `}`). Single key-value pair is created from two items
separated with arrow operator (`->`). Similarly to lists, maps can also be nested.
Keys of course must be unique for single map object.
Even though value of pair can be arbitrary expression, key
should be explicit literal, like `int`, `note`, `bool`, and `string`.
Lists and other maps can't be used as keys. Note that if string
key doesn't have any whitespaces, there is no need to use quotes around it.

Example:
```php
myMap = {
    1 -> "hello",
    @c -> "world",
    true -> false,
    "hey" -> 14,
    hey2 -> "key without quotes!",
    empty -> {},
    theList -> [1, 2, [], { inside -> ":-)" }]
};

println(myMap.size);         # 4
println(myMap.get(@c));      # world
println(myMap.get("hey"));   # 14
println(myMap.get("hey2"));  # key without quotes!
```

### Properties
* `size: int` - number of map entries (pairs)
* `keys: list` - list of keys: `{ a -> 1, b -> 2 }.keys == ["a", "b"]`
* `values: list` - list of values: `{ a -> 1, b -> 2}.values == [1, 2]`

## `void`
`void` is special data type introduced to distinguish functions returning a value from
functions that don't return anything. It can't be used in any way and the only possibility
to do something with that is getting the type of it or getting a string representation of it.

Example:
```php
println(println());    
```
It throws following error:
```
Function invocation error
Source: /.../.../scratchpad.mus
Position: line 8, column 1

No function matches following signature:
   println(void)
Did you mean:
   println(...any)

Stack trace:
[0] <root>::<entrypoint>()
```