The main purpose of SMNP, as the name stands for, is to enable you to write music sheets using simple and readable notation.
To achieve that, SMNP introduces special constructions at the syntax level, that are not known in other, general purpose programming language, like note literal or staff construction, along with base operations that can be applied on these items.

The music notation is designed to be universal across vary number of services that can consume it in order to produce some results. So far, this services includes only two audio engines: MIDI engine ([[smnp.audio.midi]]) and Synthesizer engine ([[smnp.audio.synth]]), however, it is not unlikely to not introduce some new audio services being able to consume music notes.

# Note literal
Note literal is a syntax construction that is enough to represent a single note, including its pitch, octave and duration.
This syntax is totally covered in [[Supported data types#note]] section, so in case of any doubts, please refer to this document.

The base note literal consists of `@` tag and pitch (which is case-insensitive).

Example:
```php
@c
@D#
@Eb
@F
@G#
@h
@B
@Ab
```

Optionally, you can specify an octave just next to the note's pitch. If no octave specified, the default value is 4.

Example
```php
@c4
@C5
@g#2
```

The duration also is optionally (with default value of 4) and can be changed after `:` delimiter.
The value represents the denominator (`n`) of fraction `1/n`, so:
* `1` stands for whole note (produces `1/1 = 1`)
* `2` stands for half note (produces `1/2 = 0.5`)
* `4` stands for quarter note (produces `1/4 = 0.25`)
* `8` stands for eighth note (produces `1/8 = 0.125`)
* `16` stands for sixteenth note (produces `1/16 = 0.0625`)
* and so on.

You can also put optional `d` letter at the very end of duration which stands for dotted note and extends its duration by half.

Examples:
```php
@c:4      # quarter note
@Ab:4d    # dotted quarter note (1/4 + 1/8)
@b:8      # eight note 
@C#:16d   # dotted sixteenth note (1/16 + 1/32)
```

# Staff
The staff is a container for notes, rests and commands (meta instructions) that are very enough to compose music. In SMNP environment, the staff is always of the `list<note, int, map<string><>>` type, so it is the list consisted of notes, integers (which acts as rests) and maps (which acts as commands).

Example:
```php
C = [@c, @d, @e, @f];
```
The code results in following notes:
[[notes/cdef.svg]]

You can also use _staff construction_ syntax which is a special way to construct a list of notes, integers and strings and allows you to keep correct time signature of inserted notes. Find out more about _staff construction_ at the [[Supported data types#list]] section.
```php
C = $ 4/4 @c @d @e @f ||;
```

Note, that only notes and integers (rests) are used to evaluate time signature of the measure. Strings acting as a command have no duration and are just ignored in process of evaluating the total duration of measure.

### Rests
Rest is nothing but integer placed among the notes. Value of number determines rest's length and works similar to duration part of note literal. For example:
* `1` - whole rest
* `2` - half rest
* `4` - quarter rest
* `8` - eighth rest
* `16` - sixteenth rest
* `32` - thirty-second rest
* `64` - sixty-fourth rest
* etc.

As long as rests are represented as integers, they don't support dots which make them longer with half of value, however you dot can be specified as another rest with half value of previous one, for example: dotted half pause = `[2, 4]`.

Example of using rests:
```php
notes = $ 4/4 @c @d 4 @ | @g @a 4 @c5 ||;
synth(notes);
```
This code is equivalent of:
[[notes/cd4fga8c.svg]]

### Commands
The commands are represented by maps of string keys and arbitrary values. The key determines the name of command and the associated value is a supported argument of command (it could be simple type, like `int`, `string` as well as container types, like `list` or even another `map`).

For the sake of convenience, services that consume note sheets and support some commands provides factory functions that produces a command map basing on passed values. For example, the `bpm(120)` function will produce `{ bpm -> 120 }` map. Beside the service-dependent functions, SMNP standard library provides also a common commands that can be used across each service and are supported by all of them (i.e. `velocity()`). These commands are contained in [[smnp.music.command]] module.

Example:
```php
notes = $ 4/4 instrument(20) @c @d @e @f ||;
midi(notes);
```
which is equivalent of:
```php
notes = $ 4/4 { instrument -> 20 } @c @d @e @f ||;
midi(notes);
```
The both snippets will play following notes using church organ by MIDI engine:
[[notes/cdef.svg]]


### Tuplets
Tuplets can be achieved with [[smnp.music#tuplet]] function (and its derivatives, like [[smnp.music#triplet]] and [[smnp.music#quintuplet]]).

Example:
```php
notes = $ 4/4 @g:2 @d5:2 | triplet(@c5:8, @h:8, @a:8) @g5:2 @d5 ||.flatten();
```

Note, that because of using [[smnp.music#triplet]] function which produces a list, that we are nesting in our staff (which is actually also a list), we need to make our staff flat using [[smnp.collection#listflatten]] method.

The code will play following notes: 
[[notes/starwars.svg]]

### Ties
Notes can be tied using `+` (plus) operator between `note` and `int`. This allows you to achieve arbitrary duration of note that you can meet in regular music sheets.

Example:
```php
notes = $ @c:2 @c5:2 + 2 @h:2 + 2 @a:2 + 4 @f @g:2 ||;
```
[[notes/ties1.svg]]
```php
note = $ @c + 4 + 8 + 16) ||;
println(note);                 # C4:(7/16)
```
[[notes/ties2.svg]]

Unfortunately, the _staff construction_ syntax doesn't allow you to tie notes across the measures. If you want to achieve that, you need to do some workarounds, like concatenating lists or getting rid of time signature in _staff construction_.

# Polyphony
Actually, polyphony is not a part of music notation, rather it is supported by audio services, like [[smnp.audio.midi]] and [[smnp.audio.synth]]. However, in both audio engines it works in the same way, and it can be done simply by passing multiple staffs to one notes consumer. 

For example, let's say you have following voices:
[[notes/twinkle1.svg]]
[[notes/twinkle2.svg]]

As regards the Synthesizing engine ([[smnp.audio.synth]]), notes above can be merged to one wave simply by passing both staffs as arguments of [[smnp.audio.synth#wave]] or [[smnp.audio.synth#synth]] function, as follows:
```php
twinkle1 = $ 4/4 @c @c @g @g | @a @a @g:2 ||;
twinkle2 = $ 4/4 @c @c @e @e | @f @f @e:2 ||;

twinkle = wave(twinkle1, twinkle2);
synth(twinkle);

# or just
synth(twinkle1, twinkle2);
```

As far as the MIDI engine ([[smnp.audio.midi]]) is concerned, these notes can be put into [[smnp.audio.midi#midi]] functions in exactly the same way as in the previous example:
```php
twinkle1 = $ 4/4 @c @c @g @g | @a @a @g:2 ||;
twinkle2 = $ 4/4 @c @c @e @e | @f @f @e:2 ||;

midi(twinkle1, twinkle2);
```

The both examples play the following notes:
[[notes/twinkle.svg]]
