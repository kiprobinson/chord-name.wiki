The main purpose of this library is to produce the name of a chord, given the notes in it.

|| test || table ||
-------------------
| row 1 | row 2   |

# Overview

## Name of chord with known root note

The `.getName(rootNote)` method on a chord gives the name of a chord. Since the root note is provided, there is only one possible name.

```
import {Chord, Note} from 'chord-name';

const chord = new Chord('A C E G');

// If you know the root note, use .getName(rootNote)
console.log(chord.getName('A'));

OUTPUT:
{
  "name": "Am7",
  "notes": [
    {
      "interval": "R",
      "note": new Note("A")
    },
    {
      "interval": "m3",
      "note": new Note("C")
    },
    {
      "interval": "5",
      "note": new Note("E")
    },
    {
      "interval": "7",
      "note": new Note("G")
    }
  ],
  "score": 33,
  "verbose": [ .... ]
}
```

## Name of chord _without_ known root note

You can use the `.getNames()` method to return all possible names for a chord. The names will be ranked according to how likely that is to be the name (like, what someone would call the chord).

```
import {Chord, Note} from 'chord-name';

const chord = new Chord('A C E G');

// If you want to get ALL POTENTIAL names for the set of notes, use .getNames()
console.log(chord.getNames());

OUTPUT:
[
  {
    "name": "Am7",
    "notes": [
      {
        "interval": "R",
        "note": new Note("A")
      },
      {
        "interval": "m3",
        "note": new Note("C")
      },
      {
        "interval": "5",
        "note": new Note("E")
      },
      {
        "interval": "7",
        "note": new Note("G")
      }
    ],
    "score": 33,
    "verbose": [ .... ]
  },
  {
    "name": "C6",
    "notes": [
      {
        "interval": "R",
        "note": new Note("C")
      },
      {
        "interval": "3",
        "note": new Note("E")
      },
      {
        "interval": "5",
        "note": new Note("G")
      },
      {
        "interval": "6",
        "note": new Note("A")
      }
    ],
    "score": 31,
    "verbose": [ .... ]
  },
  {
    "name": "Em(#5)add11",
    "notes": [
      {
        "interval": "R",
        "note": new Note("E")
      },
      {
        "interval": "m3",
        "note": new Note("G")
      },
      {
        "interval": "#5",
        "note": new Note("C")
      },
      {
        "interval": "11",
        "note": new Note("A")
      }
    ],
    "score": 18,
    "verbose": [ .... ]
  },
  {
    "name": "G6/9sus4(no5)",
    "notes": [
      {
        "interval": "R",
        "note": new Note("G")
      },
      {
        "interval": "6",
        "note": new Note("E")
      },
      {
        "interval": "9",
        "note": new Note("A")
      },
      {
        "interval": "4",
        "note": new Note("C")
      }
    ],
    "score": 2,
    "verbose": [ .... ]
  }
]
```

# Further Details

This package provides the following classes, which are further documented in the following pages:

* [Note](./Note-Class): A single note, without any octave information. For example, "C".
* [Pitch](./Pitch-Class): A note along with an octave. For example, "C0".
* [Chord](./Chord-Class): A collection of Notes. For example, "C E G".