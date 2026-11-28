# ხუთი ასო · Georgian Wordle

A Wordle-style word game in Georgian. Guess the five-letter Georgian word in seven tries.

- **Daily word:** everyone gets the same word each day, drawn from 442 common nouns and adjectives in their dictionary form. The English meaning is shown after each game.
- **Practice mode:** the ↻ button starts an unlimited practice round.
- **Keyboard:** the on-screen keyboard has all 33 Mkhedruli letters. On a computer you can type with a Georgian layout, or with Latin keys using the standard Georgian (KA) mapping (Shift + W R T S J Z C gives ჭ ღ თ შ ჟ ძ ჩ).
- **Difficulty:** choose a level with the switch under the title.
  - **Hard (რთული):** green letters must stay in place and yellow letters must be reused in every later guess. Shared results get a `*`.
  - **Expert (ექსპერტი):** the hard-mode rules, plus grey letters can't be used again and a yellow letter can't go back in the spot where it turned yellow. Only 5 guesses. Shared results get `**`.
  - You can only switch to a harder level before your first guess; switching to an easier one works any time.
- **Real-word check:** guesses are checked against about 19,500 five-letter Georgian words, including inflected forms like მელას ("to the fox"), so you can guess those even though they're never the answer. You can turn this off in the help menu.
- **Theme:** the sun/moon button switches between light and dark. It follows your system setting until you pick one, and remembers your choice.
- **Stats:** streaks and guess counts are saved in your browser, and you can copy a 🟩🟨⬛ result grid to share.

## Running it

It's a static site with no build step. Open `index.html` through any web server, for example:

```sh
python3 -m http.server
```

Then go to <http://localhost:8000>. To publish it, turn on GitHub Pages for the `main` branch.

`guesses.txt` holds the dictionary of valid guesses as one line of five-letter words with no separators. It is loaded with `fetch`, so opening `index.html` straight from disk (`file://`) skips the real-word check and accepts any five letters.

## Credits

The guess dictionary is every five-letter form produced by expanding the Georgian Hunspell word list by Gabriel Margiani ([wooorm/dictionaries](https://github.com/wooorm/dictionaries/tree/main/dictionaries/ka)). That list was built from word lists by Dato Bumbeishvili ([GeoWordsDatabase](https://github.com/bumbeishvili/GeoWordsDatabase), MIT License) and Kevin Scannell ([Crúbadán](http://crubadan.org/), CC BY 4.0).
