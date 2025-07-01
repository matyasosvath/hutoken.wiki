huToken uses the emMorph perl library to create lexc files which are compiled into finite state transducer. Instead of HFST (which is used by emMorph) we use foma to generate our transducer

# foma

Foma is a compiler, programming language, and C library for constructing finite-state automata and transducers for various uses.

You can read about foma [here](https://code.google.com/archive/p/foma/)

# emMorph

You can reach emMorph's github page [here](https://github.com/nytud/emMorph)

emMorph can be divided into three layers
- Source database:

    - Contains morphemes, in a lexicon, with frequency information.
    - `src`.
    - Humor.

- Converter:

    - Converts morphemes to allomorphs (phonetic form).
    - Uses `lexc`.
    - `pl`.

- HFST

