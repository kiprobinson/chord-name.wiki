There are many different chord naming conventions, and the `ChordNameOptions` class provides many options that can be configured. All options have default values, and parsing of options is very lenient (any unrecognized option value is reverted to default).

# `useFlats`

This option controls whether a note with an accidental will favor the use of a flat symbol rather or sharp symbol. For example, `F#` vs `Gb`.

Allowed values:

* `false` (_default_): A sharp symbol will be used on notes with accidentals.
* `true`: A flat symbol will be used on notes with accidentals.

# `majorSymbol`

Determines the symbol used to represent a major chord, for example `Cmaj` vs `CM`. This also affects other chords, for example `Cmaj7` vs `CM7`. Note that this interacts with the [`omitMajor`](#omitmajor) option.

Allowed values:

* `"maj"` (_default_)
* `"M"`

# `omitMajor`

Whether to omit the major symbol, when possible.

For example, if `true` a C Major chord is just `C`, but if false it is `Cmaj`.

For some chords, the major symbol cannot be omitted (for example, `Cmaj7`).

Allowed values:

* `true` (_default_): The major symbol is omitted whenever possible.
* `false`: The major symbol is always included in the chord name.

# `minorSymbol`

Determines the symbol used to represent a minor chord, for example `Cmin` vs `Cm` vs `C-`. This also affects other chords, for example `Cmin7` vs `Cm7` vs `C-7`. Note that this interacts with the [`omitMinor`](#omitminor) option.

Allowed values:

* `"m"` (_default_)
* `"min"`
* `"-"`

# `omitMinor`
  
Whether to omit minor chord symbol when possible.

If `true`, a minor chord is represented by a lower-case letter for the root note, for example `Cm` vs `c`.

Allowed values:

* `false` (_default_): A minor chord will always utilize the minor symbol (as specified in [`minorSymbol`](#minorSymbol) option).
* `true`: A minor chord will be represented by a lower-case root note name.

# `augSymbol`

Symbol to use for augmented chord.

Allowed values:

* `"aug"` (_default_)
* `"+"`

# `dimSymbol`

Symbol to use for diminished chord.

**Note:** special value of `unicode` will be changed to unicode degree symbol `ᵒ` (`\u1D52`).

Allowed values:

* `"dim"` (_default)
* `"o"`
* `"ᵒ"` (equivalent to `"\u1D52"`)
* `"unicode"` (same as above, provided for convenience)

# `unicodeAccidentals`

Whether to use unicode symbols for accidentals.

Allowed values:

* `true` (_default_): sharp is represented by `♯` (`\u266F`), flat by `♭` (`\d266D`).
* `false`: sharp is represented by `#`, flat by `b`.

# `unicodeHalfDiminished`

Whether to use unicode symbol `ø` (`\u00F8`) for half-diminished chord.

Allowed values:

* `false` (_default_): half-diminished chord is called `m7b5` chord.
* `true`: half-diminished chord is denoted by unicode symbol `ø` (`\u00F8`).

# `useHtml`

Allows certain chord names to contain HTML. This only applies to 6/9 6/11 and 2/4 chords, where HTML formatting would have the two number to be stacked on top of each other. If true, styling for the `subsub` CSS class must be provided.

Allowed values:

* `false` (_default_): HTML output will not be used in chord names. 6/9 6/11 and 2/4 chords will print as plain text.
* `true`: HTML output will be provided for certain chords:
  * 6/9 chord: `<span class="supsub"><span>6</span><span>9</span></span>`
  * 6/11 chord: `<span class="supsub"><span>6</span><span>11</span></span>`
  * 2/4 chord: `<span class="supsub"><span>2</span><span>4</span></span>`

# `verbose`

If true, `Chord.getName()` and `Chord.getNames()` will return detailed information as to _why_ it gave the name it did.

Allowed values:

* `false` (_default_): verbose information is not included in result.
* `true`: verbose information is included in result.

Example:

```javascript
new Chord('A C E G').getNames({verbose:true}):

[{
  "name": "Am7",
  "score": 33,
  "intervals": [ .... ],
  "verbose": [
    "+28 found minor third. this is a minor chord",
    "+10 found fifth",
    "-5  found dominant seventh"
  ]
},{
  "name": "C6",
  "score": 31,
  "intervals": [ .... ],
  "verbose": [
    "+30 found major third. this is a major chord",
    "+10 found fifth",
    "-9  found sixth"
  ]
},{
  "name": "Em(♯5)add11",
  "score": 18,
  "intervals": [ .... ],
  "verbose": [
    "+28 found minor third. this is a minor chord",
    "-3  found sharp fifth.",
    "-7  found eleventh (fourth)",
    "+0  m(add11) chord - eleventh chord with missing seventh"
  ]
},{
  "name": "G6/9sus4(no5)",
  "score": 2,
  "intervals": [ .... ],
  "verbose": [
    "+0  found no third. this is a suspended chord",
    "-10 missing fifth",
    "+5  found sixth - this is a 6sus chord",
    "-3  found ninth - this is a 6/9sus chord",
    "+10 found fourth. this is a sus4"
  ]
}]
```

# `returnPojo`

Determines whether the result is a POJO (plain old javascript object), or a rich object. Practically, this means whether values in `intervals[i].note` are strings or instances of the Note class.

Allowed values:

* `true` (_default_): `intervals[i].note` in result is a simple string.
* `false`: `intervals[i].note` in result is an instance of Note class.
