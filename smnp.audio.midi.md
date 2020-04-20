The [[smnp.audio.midi#midi]] module is an entire environment allowing you to use your OS-provided MIDI engine in order to consume written notes and play them or save to MIDI file.

# Reference
## Playing notes
Notes can be played using one of two available ways: the conventional one (which is highly recommended) and the MIDI-dedicated one, which is supported experimentally and its purpose is to provide a background for one of planned features that would allow you to decompile MIDI files to SMNP notes. So far, even though these plans are abandoned, the alternative notation is still available, however, this way is still **not recommended** to use, because it is not universal and is _provider-locked-in_, which means that it is only supported by this module and requires to specify `ppq` parameter to fixed value strictly related with your music sheet.

### Standard music notation
The [[Music notation]] guide instructs how to compose notes that are consumable by the [[smnp.audio.midi#midi]] function.

### PPQ-based music notation
If you specify the `ppq` parameter in the config map of [[smnp.audio.midi#midi]] function, you will switch the duration-evaluation mode to PPQ-based. PPQ stands for _Pulses Per Quarter_ and it specifies the resolution of MIDI track. In other words - it specifies the smallest unit of duration that you will be able to use in your music sheet.

As specifying the `ppq` parameter changes totally the meaning of duration in note literals, it requires an individual explanation.
Compare following notes' durations:

| Note            | `ppq` not specified | `ppq = 8`
|:---------------:|:-------------------:|:---------
| C, quarter      | `@c`                | `@c:8`
| D, half         | `@d:2`              | `@d:16`
| E, whole        | `@e:1`              | `@e:32`
| F, half dotted  | `@f:2d`             | `@f:24 # 16 (half) + 8 (quarter)`
| G, eighth       | `@g:8`              | `@g:4`
| A, sixteenth    | `@a:16`             | `@a:2`
| H, thirty-second| `@h:32`             | `@h:1`
| C, sixty-fourth | `@c:64`             | not available

## Supported commands
The [[smnp.audio.midi#midi]] function supports string command which modifies some parameters of notes sequencing.

So far, supported commands are:
| Command     | Description | Example
|:-----------:|:-----------:|:-------
| `i:<a>`     | Changes the instrument to the one with number of `<a>` for channel assigned to staff that defines the command. | `i:20` - change current instrument to church organ

# Functions
## midi
```php
midi(...notes: list<note, int, map<string><>>)                                      #1
midi(config: map<string><>, ...notes: list<note, int, map<string><>>)               #2
midi(notes: map<int><list<list<note, int, map<string><>>>>)                         #3
midi(config: map<string><>, notes: map<int><list<list<note, int, map<string><>>>>)  #4
midi(midiFile: string)                                                              #5
```
Allows you to play given notes using MIDI engine (`#1`, `#2`, `#3`, `#4`) and play existing MIDI file (`#5`).

#### Arguments
##### #2, #4
* `config` - a config map which of the following shape (all keys are optional):

| KEY | TYPE | VALUE | DEFAULT 
|:---:|:----:|:-----:|:-------
| bpm | `int` | Tempo determined as a number of beats per minute. | 120
| ppq | `int` | The _Pulses Per Quarter_ - a MIDI parameter which determines the resolution of MIDI events list. Specifies the smallest/atomic unit of time used to play notes. If specified, it disables the default way to determining a duration of notes and switches it to _ticks_. For example, if `PPQ = 2` the `@c:1` is eight note, the `@c:2` is the quarter note, the `@c:4` is half note and `@c:8` is whole note. | -
| output | `string` | The output MIDI file, where notes are intended to be written. If specified, the notes won't be played, only written to MIDI file. | -
| instrument | `int` | Instrument intended to be used | `0` (piano)
| velocity | `float` | The velocity of sounds in range between `0.0` and `1.0` | `1.0`

##### #1, #2
* `notes` - is a list of staffs that are intended to be played polyphonically. Each staff is played using different channel (the MIDI's limit is up to 16 channels). Thanks to that, each staff can be played by different instrument. If you need to have more than 16 polyphonic lines, look at `#3` and `#4` respectively.

##### #3, #4
* `notes` - is a map that assigns a list of staff that are intended to be played polyphonically to given channel.
It allows you to make use of special channel (for example the 10th for drums) as well as to have more than 16 polyphonic lines (still there is limit to have up to 16 channels/different instruments).

##### #5
* `midiFile` - the name of MIDI file intended to be played

##### Supported music sheet commands
Both `instrument` and `velocity` parameters of `config` argument (see the previous table) can act as a command with exactly the same arguments syntax and can be placed inside the `notes` staffs (please refer to [[Music notation#Commands]] to find out more about commands).

## midiHelp
```php
midiHelp(command: string)                                                                       #1
midiHelp(instrument: int, bpm: int = 120, begin: note = @C1, end: note = @H9, channel: int = 1) #2
```
Allows to obtain some useful info about your OS' MIDI engine (`#1`). Allows you to perform sound test of selected instrument (`#2`) using configurable notes range.

#### Arguments
##### #1
* `command` - is the command which determines the category of info you'd like to obtain. Supported commands are:
  * `instruments` - this command lists all instruments with their numbers available in your OS' MIDI engine that are ready to be used in your music sheets

##### #2
* `instrument` - the number of instrument to be tested
* `bpm` - the tempo of executing test
* `begin` - the range-beginning note
* `end` - the range-ending note
* `channel` - the channel intended to be used for test
```

## instrument
```php
instrument(instrument: int)
```
Factory function for `instrument` command, which changes instrument intended to be used by [[smnp.audio.midi#midi]] function.

##### Arguments
* `instrument` - the ID of MIDI instrument

##### Output
* a command map