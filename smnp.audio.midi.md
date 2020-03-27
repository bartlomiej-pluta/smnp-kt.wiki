# Functions
## midi
```
midi(...notes: list<note, int, string>)
midi(config: map<string><>, ...notes: list<note, int, string>)
midi(notes: map<int><list<list<note, int, string>>>)
midi(config: map<string><>, notes: map<int><list<list<note, int, string>>>)
```

## midiHelp
```
midiHelp(command: string)
midiHelp(instrument: int, bpm: int = 120, begin: note = @C1, end: note = @H9, channel: int = 1)
```