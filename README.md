# Reborn to be a goat: quiz snapshot

A versioned record of the public Thai quiz [เกิดใหม่เป็นแพะซะแล้ว?!](https://ooopenlab.cc/quiz/BaaaIamaGoatnowTH).

**Disclaimer:** the quiz, its text and its images belong to OOOPEN Lab. This repository only records what is publicly visible to a visitor.

## How the monitor works

1. Reads the quiz data embedded in the public question page.
2. Plays the quiz in a cloud browser to confirm the flow and reach each result.
3. Compares with the previous commit and commits only meaningful changes.

## Files

- `quiz/flow.json`: screens in order. Options are listed in the order they were created; the site shuffles them on screen.
- `quiz/results/`: one file per result goat.
- `quiz/images.json`: image URLs (no image files are stored).
- `quiz/meta.json`: counts and date checked.
