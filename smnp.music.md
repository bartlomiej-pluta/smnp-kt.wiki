# Functions
## `noteFromInt(intPitch: int, numerator: int, denominator: int)`
## `noteFromInt(intPitch: int, duration: int, dot: bool)`
## `range(begin: note, end: note, filter: string = "all", duration: int = 4, dot: bool = false)`
## `transpose(value: int, ...notes: <note, int, string>)`
## `transpose(value: int, notes: list<note, int, string>)`
## `triplet(a: note, b: note, c: note)`
## `quintuplet(a: note, b: note, c: note, d: note, e: note)`
## `tuplet(sub: int, ...notes: note)`
## `semitones(...notes: <note, int, string>)`
## `semitones(staff: list<note, int, string>)`
## `transposeTo(target: note, ...notes: <note, int, string>)`
## `transposeTo(target: note, staff: list<note, int, string>)`

# Methods
## `note.withOctave(octave: int)`
## `note.withDuration(duration: int)`
## `note.withDuration(numerator: int, denominator: int)`
## `note.transpose(value: int)`
## `note.toInt()`