A Note represents a musical note, devoid of any pitch information. For example, a "C" note is just a C, not a C4, C5, etc.

```
import {Note} from 'chord-name';

const c = new Note('C');

const cSharp = new Note('C#');
// Unicode sharp symbol also allowed;
// const cSharp = new Note('C♯');
// const cSharp = new Note('C\u266F');

const dFlat = new Note('Db');
// Unicode flat symbol also allowed:
// const dFlat = new Note('D♭')
// const dFlat = new Note('D\u266D')

cSharp.equals(dFlat); // true because these are the same note

// .toString() method prints the note name using default options
console.log(cSharp.toString()); // C♯
console.log(dFlat.toString());  // C♯
```

# Get Note Name

You can print a note (convert it to a string) using `.toString()`, but this will always use the default options: or `.getName(options)`:

```
console.log(new Note('C#').toString()); // C♯
console.log(new Note('Db').toString()); // C♯
```

For more control, you can use `.getName(options)`. The [options object](./Chord-Name-Options) accepts many parameters, but the only ones that matter in naming an individual note are `useFlats` and `unicodeAccidentals`:

```
console.log(new Note('C#').getName({useFlats: true}));  // D♭
console.log(new Note('Db').getName({useFlats: false})); // C♯

console.log(new Note('C#').getName({unicodeAccidentals: false})); // C#
console.log(new Note('Db').getName({useFlats: true, unicodeAccidentals: false})); // Db
```

# Other Methods

```
// getId() - how many half steps above C this note is
console.log(new Note('C').getId());  // 0
console.log(new Note('C#').getId()); // 1
console.log(new Note('B').getId());  // 11

// transpose(n) - transposes this note n half-steps
console.log(new Note('C').transpose(0).toString());   // C
console.log(new Note('C').transpose(5).toString());   // F
console.log(new Note('C').transpose(-2).toString());  // A♯
console.log(new Note('C').transpose(12).toString());  // C
console.log(new Note('C').transpose(23).toString());  // B
console.log(new Note('C').transpose(-23).toString()); // C♯

// interval(that) - how many half-steps to get from this to that.
console.log(new Note('C').interval('C'));  // 0
console.log(new Note('C').interval('C#')); // 1
console.log(new Note('C').interval('B'));  // 11
```
