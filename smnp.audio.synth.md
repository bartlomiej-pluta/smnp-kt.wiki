The `smtp.audio.synth` module is an equivalent of [Synthesising module](https://github.com/bartlomiej-pluta/Simple-Music-Notation-Processor#synthesising-module) of Python-based _SMNP_ implementation and simply allows you to synthesise your custom sound starting with pure sine waves. It can be achieved by specifying an overtones and applying desired envelope to result signal. The sounds can be combined horizontally (to create melody) and vertically (to create harmony/chords). Eventually, it allows you toy compose a complete, polyphonic music pieces.

# Reference
The reference is based on [Synthesising module documentation](https://github.com/bartlomiej-pluta/Simple-Music-Notation-Processor#synthesising-module) with slight changes that reflect improves and modifications in Kotlin-based SMNP implementation.

## Synthesising process
Synthesising process consists of two stages: compiling notes and playing wave. Depending on your needs the stages can be performed separately in different functions or merged to just one call.

First of all you need to compile notes in order to have wave (which is of `list<int>` type) using [[smnp.audio.synth#wave]] function. Then already compiled wave can be finally synthesised with [[smnp.audio.synth#synth]] function.

```
notes = [@c, @d, @e, @f];
compiledWave = wave(notes);
synth(compiledWave);
```
Above code is really simple, so you can get rid of wave function invocation and pass notes directly to synth function:
```
synth([@c, @d, @e, @f]);
```
Or even use a new, _staff construction_ syntax:
```
synth($ 4/4 @c @d @e @f ||);
```
![](https://github.com/bartlomiej-pluta/Simple-Music-Notation-Processor/blob/master/img/notes/cdef.png)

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

As long as rests are represented as integers, they don't supports dots which make them longer with half of value, however you dot can be specified as another rest with half value of previous one, for example: dotted half pause = `[2, 4]`.

Example of using rests:
```
notes = $ 4/4 @c @d 4 @ | @g @a 4, @c5 ||;
synth(notes);
```
This code will play following notes: 
![](https://github.com/bartlomiej-pluta/Simple-Music-Notation-Processor/blob/master/img/notes/cd4fga8c.png)

### Polyphony
You can have as many note staffs as you want and you are still able to merge them to one wave, that can be played later.

Both [[smnp.audio.synth#wave]] function and [[smnp.audio.synth#synth]] function accept multiple lists of notes as arguments. If you pass more than one list, all of them will be merged and normalised to achieve polyphonic effect.

Let's say you have following voices:
* ![](https://github.com/bartlomiej-pluta/Simple-Music-Notation-Processor/blob/master/img/notes/twinkle1.png)
* ![](https://github.com/bartlomiej-pluta/Simple-Music-Notation-Processor/blob/master/img/notes/twinkle2.png)

Notes above can be merged to one wave, as follows:
```
twinkle1 = $ 4/4 @c @c @g @g | @a @a @g:2 ||;
twinkle2 = $ 4/4 @c @c @e @e | @f @f @e:2 ||;
twinkle = wave(twinkle1, twinkle2);
synth(twinkle);

# or just
synth(twinkle1, twinkle2);
```

The result is: 
![](https://github.com/bartlomiej-pluta/Simple-Music-Notation-Processor/blob/master/img/notes/twinkle3.png)

### Tuplets
Tuplets can be achieved with [[smnp.music#tuplet]] function (and its derivatives, like [[smnp.music#triplet]] and [[smnp.music#quintuplet]]).

Example:
```
notes = $ 4/4 @g:2 @d5:2 | triplet(@c5:8, @h:8, @a:8) @g5:2 @d5 ||.flatten();
synth(notes);
```

the code will play following notes: 
![](https://github.com/bartlomiej-pluta/Simple-Music-Notation-Processor/blob/master/img/notes/starwars.png)

### Ties
Notes can be tied using `+` (plus) operator between `note` and `int`. This allows you to achieve arbitrary duration of note that you can meet in regular music sheets.

Example:
```
x = @c + 8;
println(x == @c:4d);        # true

x = @c + 8 + 8;
println(x == @c:2);         # true

notes = $ @c:2 @c5:2 + 2 @h:2 + 2 @a:2 @a @f @g:2 ||;

println(@c + 4 + 8 + 16);   # C4:(11/16)
```

# Functions
## wave
```
wave(config: map<string><>, notes: ...list<note, int, string>)
wave(...notes: list<note, int, string>)
```
Compiles a given notes to wave, which is represented by list of integers with values between 0 and 255. You can pass additional config object which is a map overriding default configuration parameters.

#### Arguments
* `config` - a config map of following schema:

| KEY | TYPE | VALUE | DEFAULT  
|:---:|:----:|:-----:|:-----
| bpm | `int` | Tempo determined as a number of beats per minute. | 120
| overtones | list<float> | A list of magnitudes of index-determined overtones. | `[1.0, 0.7, 0.5, 0.3]`
| tuning | `float` | A base frequency for _A4_ sound | 440.0
| envelope | `map<string><>` | A config map that determines wave's envelope with respective parameters | `{ name -> "adsr", p1 -> 0.1, p2 -> 0.3, p3 -> 0.8, s -> 0.8 }`

* `notes` - a list of items intended for compilation to wave. Strings are not supported, however, because of compatibility with  [smnp.audio.midi](https://github.com/bartlomiej-pluta/smnp/wiki/smnp.audio.midi/) module are accepted and simply ignored.

#### Output
* `list<int>` - compiled wave ready to be played via `synth()` function

#### Example
```
notes = [@c, @c, @g, @g, @a, @a, @g:2, @f, @f, @e, @e, @d, @d, @c:2];
music = wave({ bpm -> 170, overtones -> [0.7, 0.0, 0.0, 0.2, 0.0, 0.0, 0.1] }, notes);
synth(music);
```

## synth
```
synth(wave: list<int>)                                          #1
synth(config: map<string><>, notes: ...list<note, int, string>) #2
synth(...notes: list<note, int, string>)                        #3
```
Synthesises produced wave (`#1`) or calls internaly [smnp.audio::wave](https://github.com/bartlomiej-pluta/smnp/wiki/smnp.audio.synth#wave) function and then synthesises it (`#2`, `#3`).

#### Arguments
* `wave` - a wave in the form of lists of integers with values between 0 and 255 (one byte)
* `config` - see [smnp.audio::wave](https://github.com/bartlomiej-pluta/smnp/wiki/smnp.audio.synth#wave)
* `notes` - see [smnp.audio::wave](https://github.com/bartlomiej-pluta/smnp/wiki/smnp.audio.synth#wave)

#### Example
```
wave = wave(range(@c, @c5, "diatonic"));
synth(wave);
```

## adsr
```
adsr(p1: float = 0.1, p2: float = 0.3, p3: float = 0.8, s: float = 0.8)
```
Produces ADSR (_Attack-Decay-Sustain-Release_) wave envelope of given parameters. In fact, it produces a config map
that is parsed by [smnp.audio::wave](https://github.com/bartlomiej-pluta/smnp/wiki/smnp.audio.synth#wave) function.

#### Arguments
* `p1` - (values between 0.0 and 1.0) the end point of _Attack_ 
* `p2` - (values between 0.0 and 1.0) the end point of _Decay_ 
* `p3` - (values between 0.0 and 1.0) the end point of _Sustain_ 
* `s` - (values between 0.0 and 1.0) the const level of _Sustain_ phase

#### Output
* `map<string><string, float>` - a config map that represents the configured ADSR envelope

#### Example
```
notes = range(@c, @c5);
wave = wave({ envelope -> adsr(0.2, 0.3, 0.9, 0.8) }, notes);
synth(wave);
```

## constant
```
constant()
```
Produces constant wave envelope with value of 1.0. In fact, it produces a config map
that is parsed by [smnp.audio::wave](https://github.com/bartlomiej-pluta/smnp/wiki/smnp.audio.synth#wave) function.

#### Output
* `map<string><string>` - a config map that represents the constant envelope - actually it is exactly `{ name -> "const" }`

#### Example
```
notes = range(@c, @c5);
wave = wave({ envelope -> constant() }, notes);
synth(wave);
```