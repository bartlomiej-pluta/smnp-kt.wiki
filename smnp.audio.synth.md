The `smtp.audio.synth` module is an equivalent of [Synthesizing module](https://github.com/bartlomiej-pluta/Simple-Music-Notation-Processor#synthesising-module) of Python-based _SMNP_ implementation and simply allows you to synthesize your custom sound starting with pure sine waves. 

# Reference
## Playing notes
The [[Music notation]] guide instructs how to compose notes that are consumable by the fundamental functions of this module.

## Designing the shape of sound
### Overtones
### Envelope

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