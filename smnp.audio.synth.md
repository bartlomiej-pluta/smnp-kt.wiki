The `smtp.audio.synth` module is an equivalent of [Synthesizing module](https://github.com/bartlomiej-pluta/Simple-Music-Notation-Processor#synthesising-module) of Python-based _SMNP_ implementation and simply allows you to synthesize your custom sound starting with pure sine waves. 

# Reference
## Playing notes
The [[Music notation]] guide instructs how to compose notes that are consumable by the fundamental functions of this module.

## Modelling the shape of sound
The `smnp.audio.synth` module allows you to model your custom sound and use it to compose music. You can specify both the overtones and envelope shape, which are the key element that impacts the final sound shape.

### Overtones
Overtones allow you to specify the sound of single note being compiled. In fact each note can be composed from sine waves with greater and greater frequencies. The `overtones` parameter is a list of float values, that represents a quotient of influence each overtone to output wave's amplitude. First value at the list is related to fundamental tone. Second one is related to first overtone (second harmonic), the third one is related to second overtone (third harmonic) and so on. You can read more about overtones at [Wikipedia](https://en.wikipedia.org/wiki/Overtone).

To disable overtone simply put `0.0` at proper place of list. For example sound with `overtones = [1.0, 0.0, 0.3]` consists only of fundamental tone with magnitude equal to `1.0` of total magnitude and third harmonic with magnitude equal to 0.3 of total magnitude. No other overtones are enabled.

#### Examples (with corresponding plots):
##### Example 1 (1 overtone - ideal pitchfork sound)
```php
#                           v 1st                    
wave = wave({ overtones -> [1.0] }, [@a:64]) # a = 440 Hz
plot({ title -> "wave" }, { name -> "wave", y -> wave })
plot({ title -> "spectrum" }, { name -> "spectrum", y -> fft(wave) })
```
[[plots/overtones/wave1.svg]]
[[plots/overtones/spectrum1.svg]]

##### Example 2 (2 overtones)
```php
#                           v 1st     v 3rd
wave = wave({ overtones -> [0.7, 0.0, 0.3] }, [@a:64])
plot({ title -> "wave" }, { name -> "wave", y -> wave })
plot({ title -> "spectrum" }, { name -> "spectrum", y -> fft(wave) })
```
[[plots/overtones/wave2.svg]]
[[plots/overtones/spectrum2.svg]]

##### Example 3 (3 overtones)
```php
#                           v 1st     v 3rd                v 14th
wave = wave({ overtones -> [0.5, 0.0, 0.3] + (10 ^ 0.0) + [0.2] }, [@a:64])
plot({ title -> "wave" }, { name -> "wave", y -> wave })
plot({ title -> "spectrum" }, { name -> "spectrum", y -> fft(wave) })
```
[[plots/overtones/wave3.svg]]
[[plots/overtones/spectrum3.svg]]

### Envelope
The envelope has the impact on magnitude of the sound.
It is a simple function with domain covering the single note sound length and with values between `0.0` and `1.0`.
Envelope is applied after overtones generation and it simulates the time-aspect of the sound: the key press, key release and so on.

As the [[smnp.audio.synth#wave]] and [[smnp.audio.synth#synth]] functions support config maps, they accept envelopes config maps set as the value of `envelope` key (see [[smnp.audio.synth#wave]]).
Because the envelope is represented also by config map, [[smnp.audio.synth]] module provides also factory functions for each supported envelope, which accept arguments as parameters and provides proper config map. 

Even though you can simply pass the config map to the [[smnp.audio.synth#wave]] and [[smnp.audio.synth#synth]] functions, it is rather recommended to use factory functions because of getting rid of boilerplate.

So far, [[smnp.audio.synth]] _out-of-the-box_ provides two types of envelopes: _ADSR_ and _constant_.

#### ADSR
The _ADSR_ stands for _Attack-Decay-Sustain-Release_ and models the 4-stages sound progress ([source](https://en.wikipedia.org/wiki/Envelope_(music)#ADSR)):
* _Attack_ is the time taken for initial run-up of level from nil to peak, beginning when the key is pressed.
* _Decay_ is the time taken for the subsequent run down from the attack level to the designated sustain level.
* _Sustain_ is the level during the main sequence of the sound's duration, until the key is released.
* _Release_ is the time taken for the level to decay from the sustain level to zero after the key is released.

##### Shape
Following plot shows the ADSR envelope shape with given parameters:
* `p1 = 0.2`
* `p2 = 0.4`
* `p3 = 0.8`
* `s = 0.7`

[[plots/envelopes/adsr.svg]]
Note, that the plot is generated for `L = 10000` samples.
So the corresponding points of stages can be calculated as follows:
* `p1x = p1 * L = 0.2 * 10000 = 2000`
* `p2x = p2 * L = 0.4 * 10000 = 4000`
* `p3x = p3 * L = 0.8 * 10000 = 8000`

##### Example
```php
wave1 = wave({ envelope -> adsr(0.2, 0.4, 0.7, 0.7) }, [@c:8]);
wave2 = wave({ envelope -> adsr(0.5, 0.7, 0.9, 0.3) }, [@c:8]);
plot({ title -> "wave1" }, { name -> "wave1", y -> wave1 });
plot({ title -> "wave2" }, { name -> "wave2", y -> wave2 });
```
This code results in following plots (please compare the magnitudes of produced sounds):
[[plots/envelopes/wave1.svg]]
[[plots/envelopes/wave2.svg]]

#### Constant
The _constant_ envelope does not change the sound shape at all. Technically, it is a constant function of `1.0` value, so it returns an unchanged sound with the max magnitude.

##### Shape
Following plot shows the constant envelope shape:
[[plots/envelopes/constant.svg]]

##### Example
```php
overtones = [1.0];
adsr = wave({ envelope -> adsr(0.2, 0.4, 0.7, 0.7), overtones -> overtones }, [@c:16]);
const = wave({ envelope -> constant(), overtones -> overtones }, [@c:16]);
plot({ title -> "adsr" }, { name -> "adsr", y -> adsr });
plot({ title -> "const" }, { name -> "const", y -> const });
```
This code results in following plots (please compare the magnitudes of produced sounds):
[[plots/envelopes/adsr1.svg]]
[[plots/envelopes/const1.svg]]

# Functions
## wave
```php
wave(config: map<string><>, notes: ...list<note, int, map<string><>>)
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
| velocity | `float` | The velocity of sounds in range between `0.0` and `1.0` | `1.0`

* `notes` - a list of items intended for compilation to wave. Strings are not supported, however, because of compatibility with  [[smnp.audio.midi]] module are accepted and simply ignored.

#### Supported music sheet commands
All parameters of `config` argument (see the previous table) can act as a command with exactly the same arguments syntax and can be placed inside the `notes` staffs (please refer to [[Music notation#Commands]] to find out more about commands).

#### Output
* `list<int>` - compiled wave ready to be played via `synth()` function

#### Example
```php
notes = [@c, @c, @g, @g, @a, @a, @g:2, @f, @f, @e, @e, @d, @d, @c:2];
music = wave({ bpm -> 170, overtones -> [0.7, 0.0, 0.0, 0.2, 0.0, 0.0, 0.1] }, notes);
synth(music);
```

## synth
```php
synth(wave: list<int>)                                          #1
synth(config: map<string><>, notes: ...list<note, int, map<string><>>) #2
synth(...notes: list<note, int, string>)                        #3
```
Synthesises produced wave (`#1`) or calls internally [[smnp.audio.synth#wave]] function and then synthesises it (`#2`, `#3`).

#### Arguments
* `wave` - a wave in the form of lists of integers with values between 0 and 255 (one byte)
* `config` - see [[smnp.audio.synth#wave]]
* `notes` - see [[smnp.audio.synth#wave]]

#### Example
```php
wave = wave(range(@c, @c5, "diatonic"));
synth(wave);
```

## adsr
```php
adsr(p1: float = 0.1, p2: float = 0.3, p3: float = 0.8, s: float = 0.8)
```
Produces ADSR (_Attack-Decay-Sustain-Release_) wave envelope of given parameters. In fact, it produces a config map
that is parsed by [[smnp.audio.synth#wave]] function. Find out more on [[smnp.audio.synth#adsr]].

#### Arguments
* `p1` - (values between 0.0 and 1.0) the end point of _Attack_ 
* `p2` - (values between 0.0 and 1.0) the end point of _Decay_ 
* `p3` - (values between 0.0 and 1.0) the end point of _Sustain_ 
* `s` - (values between 0.0 and 1.0) the const level of _Sustain_ phase

#### Output
* `map<string><string, float>` - a config map that represents the configured ADSR envelope

#### Example
```php
notes = range(@c, @c5);
wave = wave({ envelope -> adsr(0.2, 0.3, 0.9, 0.8) }, notes);
synth(wave);
```

## constant
```php
constant()
```
Produces constant wave envelope with value of 1.0. In fact, it produces a config map
that is parsed by [[smnp.audio.synth#wave]] function. Find out more on [[smnp.audio.synth#constant]].

#### Output
* `map<string><string>` - a config map that represents the constant envelope - actually it is exactly `{ name -> "const" }`

#### Example
```php
notes = range(@c, @c5);
wave = wave({ envelope -> constant() }, notes);
synth(wave);
```

## overtones
```php
overtones(overtones: list<float>)
```
Factory function for `overtones` command, which changes the overtones of wave being created.

#### Arguments
* `overtones` - the list of overtones' magnitudes (see [[smnp.audio.synth#Overtones]])

#### Output
* a command map

## envelope
```php
envelope(envelope: map<string><>)
```
Factory function for `envelope` command, which changes the envelope of wave being created.

#### Arguments
* `envelope` - the config map of envelope (see [[smnp.audio.synth#Envelope]])

#### Output
* a command map

#### Example
```php
synth($ 3/4 @c @e @g | envelope(adsr(0.1, 0.15, 0.3, 0.7)) @c5 @g @e | @c:2d ||);
```

## tuning
```php
tuning(tuning: float)
```
Factory function for `tuning` command, which changes the tuning of produced wave.

#### Arguments
* `tuning` - the frequency [Hz] for `@A4` note

#### Output
* a command map

## bpm
```php
bpm(bpm: int)
```
Factory function for `bpm` command, which changes the tempo in produced wave.

#### Arguments
* `bpm` - the tempo value as number of beats (quarter notes) per minute

#### Output
* a command map