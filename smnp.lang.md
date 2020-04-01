The `smnp.lang` module provides essential functions and methods that haven't been implemented directly in SMNP interpreter. The `smnp.lang` is kind of privileged because of fact, that it is implicitly loaded in _each_ SMNP script, even without any `import` statement. 

# Constructors
Constructors technically are nothing but functions. They just "emulate" real constructors from other general purpose programming languages that support object-oriented programming paradigm.
## Int
```php
Int(value: <int, float>)
```
Creates new `int` from other `int` or `float`.
The construction is typically used in other stdlib modules to round `float` types down.

#### Example
```php
x = 3.14;
y = Int(x);

println(typeOf(y)); # int
println(y);         # 3
```

## Note
```php
Note(pitch: string, octave: int, duration: int, dot: bool)               #1
Note(pitch: string, octave: int, durNumerator: int, durDenominator: int) #2
```
Creates new `note` with given parameters.

#### Arguments
##### Common for #1 and #2
* `pitch` - the pitch of note. Available values: `C, Cb, C#, D, Db, D#, E, ...`
* `octave` - the octave of note
##### #1
* `duration` - the denominator of fraction that determines the duration of note: `1 = whole, 2 = half, 4 = quarter, ...`
* `dot` - an optional dot which extends the note duration by half of its value
##### #2
* `durNumerator` - together with `durDenominator ` determines the total duration of note:
```
When: 
durNumerator == durDenominator -> whole note
durNumerator == 0.5 * durDenominator -> half note
durNumerator == 0.25 * durDenominator -> quarter note
...
```
* `durDenominator` - as above

#### Example
```php
x = Note("Eb", 3, 16, true);
y = Note("Eb", 3, 3, 32);
println(x == @Eb3:16d);        # true
println(y == @Eb3:16d);        # true
```

# Functions
## typeOf
```php
typeOf(item)
```
Returns the type name of passed item.

#### Example
```php
println(typeOf(14));                        # integer
println(typeOf(@A#));                       # note
println(typeOf([1, 2, 3]));                 # list
println(typeOf([@c, @d, 4]));               # list
println(typeOf({ c -> @c, d -> @d }));      # map
```

# Methods
## list.get
```php
list.get(index: int)
```
Returns list element of given index or throws error if index is greater than `list.size - 1`.

#### Example
```php
myList = [1, 2, 3, 4];
lastElement = myList.get(3);
println(lastElement);           # 4
```

## map.get
```php
map.get(key: <int, note, string, bool>)
```
Returns map element associated with given key or throws an error if key doesn't exist in the map.

#### Example
```php
myMap = {
    true -> false,
    @Eb3:2d -> 14,    
    hello -> "world"
};

element = myMap.get("hello");
println(element);               # world
```

## string.charAt
```php
string.charAt(index: int)
```
Returns string's character of given index or throws error if index is greater than `string.length - 1`.

#### Example
```php
x = "hello";
println(x.charAt(1));    # e
```

## \<any\>.toString
```php
<any>.toString()
```
Returns a string representation of object.