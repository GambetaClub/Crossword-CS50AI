<p align="center"><img src=".github/icon.svg" width="96" height="96" alt="Crossword-CS50AI icon"></p>

<div align="center">

# Crossword generator

**An AI that fills a crossword grid from a word list.**

</div>

Coursework: the *Crossword* project of Harvard's [CS50 AI](https://cs50.harvard.edu/ai/).

<p align="center"><img src="output.png" alt="A crossword filled by the program with words such as INTELLIGENCE, LOGIC and SEARCH" width="700"></p>

## How it works

The puzzle is a constraint satisfaction problem: node consistency, then AC-3 arc consistency, then backtracking that picks the most constrained word first and tries the least restricting values first.

## How to run

```sh
pip install "pillow<10"
python generate.py data/structure1.txt data/words1.txt output.png
```

The image argument is optional. Pillow is only needed to save an image.

## Credits

- Course starter code: `crossword.py`, the loading, printing, image saving and `main` parts of `generate.py`, the files in `data/` and the bundled Open Sans font.
- Mine: the solver methods in `generate.py`, from node consistency through backtracking.
