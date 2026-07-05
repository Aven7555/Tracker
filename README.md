# Macro Tracker

A simple iPhone-friendly macro tracker for grocery runs and daily eating.

## Main flow

```text
Scan or key in food -> confirm nutrition numbers -> add to today -> check remaining macros
```

## What it does

- Set your own daily calories, protein, carbs and fat targets.
- Add food manually from nutrition facts or raw/cooked food values.
- Upload a nutrition facts photo and use OCR to fill numbers.
- Confirm or edit OCR values before adding food.
- See total protein, carbs, fat and calories for the day.
- See how much macro is still left.
- Automatically remembers your recent foods after you add them.
- Copy your daily macro summary.
- Add to iPhone Home Screen as a PWA.

## Calculation formula

```text
Your portion macro = your grams / label grams x label macro

Protein calories = protein grams x 4
Carb calories = carb grams x 4
Fat calories = fat grams x 9
```

Example:

```text
Chicken breast label: 100g = 23g protein
You eat: 150g
Protein = 150 / 100 x 23 = 34.5g
```

## GitHub Pages setup

Upload these files to the root of your GitHub repository:

```text
index.html
manifest.webmanifest
sw.js
icon.svg
icon-180.png
icon-192.png
icon-512.png
README.md
```

Then:

1. Go to `Settings`.
2. Go to `Pages`.
3. Source: `Deploy from a branch`.
4. Branch: `main`.
5. Folder: `/root`.
6. Save.
7. Wait 1-3 minutes.
8. Open the Pages URL on iPhone Safari.
9. Tap Share > Add to Home Screen.

## OCR note

OCR is only a helper. Always check the nutrition facts after scanning because small label text can be misread.
