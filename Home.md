# Overview

The main purpose of this library is to produce the name of a chord, given the notes in it.

## Methodology

Beyond well-defined chords like majors/minors/sevenths, there can be surprising variation in what a chord is called. What I've written reflects my best understanding of chord names, but I'm [always open to feedback](https://github.com/kiprobinson/chord-name/issues).

### Two-note chords

I need to make a special mention of two-note chords. In the traditional definition of "chord", at least three notes are required to define a chord. But that completely ignores the ubiquitous power chord! Rather than throw an error, my algorithm will return the following names for two-note chords:


| Intervals                | Name                     | Example          |
|--------------------------|--------------------------|------------------|
| Root + minor third       | \<root\>m(no5)           | C + E♭ = Cm(no5) |
| Root + major third       | \<root\>(no5)            | C + E = C(no5)   |
| Root + flat fifth        | \<root\>dim5             | C + G♭ = Cdim5   |
| Root + fifth             | \<root\>5                | C + G = C5       |
| Root + sharp fifth       | \<root\>aug5             | C + G♯ = Caug5   |
| _All other combinations_ | \<root\>\~\<other-note\> | C + A = C\~A     |

I'm really not happy with that "All other combinations" row, but it's the best I could come up with. I'm [certainly open to feedback](https://github.com/kiprobinson/chord-name/issues) if you have a better idea!

## Example - Get name of chord with known root note

The `.getName(rootNote)` method on a chord gives the name of a chord. Since the root note is provided, there is only one possible name.

```
const {Chord} = require('chord-name');

const chord = new Chord('A C E G');

// If you know the root note, use .getName(rootNote)
console.log(chord.getName('A'));

OUTPUT:
{
  "name": "Am7",
  "intervals": [
    {
      "interval": "R",
      "note": "A"
    },
    {
      "interval": "m3",
      "note": "C"
    },
    {
      "interval": "5",
      "note": "E"
    },
    {
      "interval": "7",
      "note": "G"
    }
  ],
  "score": 33
}
```

## Example: Get name of chord _without_ known root note

You can use the `.getNames()` method to return all possible names for a chord. The names will be ranked according to how likely that is to be the name (like, what someone would call the chord).

```
const {Chord} = require('chord-name');

const chord = new Chord('A C E G');

// If you want to get ALL POTENTIAL names for the set of notes, use .getNames()
console.log(chord.getNames());

OUTPUT:
[
  {
    "name": "Am7",
    "intervals": [
      {
        "interval": "R",
        "note": "A"
      },
      {
        "interval": "m3",
        "note": "C"
      },
      {
        "interval": "5",
        "note": "E"
      },
      {
        "interval": "7",
        "note": "G"
      }
    ],
    "score": 33
  },
  {
    "name": "C6",
    "intervals": [
      {
        "interval": "R",
        "note": "C"
      },
      {
        "interval": "3",
        "note": "E"
      },
      {
        "interval": "5",
        "note": "G"
      },
      {
        "interval": "6",
        "note": "A"
      }
    ],
    "score": 31
  },
  {
    "name": "Em(♯5)add11",
    "intervals": [
      {
        "interval": "R",
        "note": "E"
      },
      {
        "interval": "m3",
        "note": "G"
      },
      {
        "interval": "♯5",
        "note": "C"
      },
      {
        "interval": "11",
        "note": "A"
      }
    ],
    "score": 18
  },
  {
    "name": "G6/9sus4(no5)",
    "intervals": [
      {
        "interval": "R",
        "note": "G"
      },
      {
        "interval": "6",
        "note": "E"
      },
      {
        "interval": "9",
        "note": "A"
      },
      {
        "interval": "4",
        "note": "C"
      }
    ],
    "score": 2
  }
]
```

# Further Details

This package provides the following classes, which are further documented in the following pages:

* [Note](./Note-Class): A single note, without any octave information. For example, "C".
* [Pitch](./Pitch-Class): A note along with an octave. For example, "C0".
* [Chord](./Chord-Class): A collection of Notes. For example, "C E G".