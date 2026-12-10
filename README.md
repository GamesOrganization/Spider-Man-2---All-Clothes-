# Spider Wardrobe

![Spider-Man 2 - All Clothes](imagens/social-preview-spider-man-2.png)

**English** | [Português (BR)](README.pt-BR.md)

A notepad to rate the suits of **Marvel's Spider-Man 2**, split between **Peter Parker** and **Miles Morales**. You can play with a friend (or a group) and compare everyone's ratings.

> Fan project, unofficial and non-profit. Marvel's Spider-Man 2, its characters and suits belong to Marvel, Sony and Insomniac Games.

## Features

- One tab per hero, with the suits in the same order as the in-game menu
- Cards that open when you click them, showing each person's rating
- Main color of each suit (it counts toward the average) and its color variations (they don't)
- Up to 8 people, with the overall average and each person's average
- Search, filters (missing ratings, favorites, by update) and sorting by rating
- Ratings backup as a `.json` file
- Available in English and Portuguese (BR): it opens in your browser's language and has a button to switch

## How to use

1. Download the project (green **Code > Download ZIP** button) and extract it
2. Open `index.html` in your browser (Chrome, Edge, Firefox...)
3. Open **People and backup**, type the names of the people rating and click **Add person** if needed
4. Pick Peter or Miles, click a suit and give your ratings from 0 to 10

It also works on GitHub Pages: go to **Settings > Pages**, choose the `main` branch and the `/ (root)` folder.

## Where your ratings are saved

Ratings are saved **only in the browser** you used. If you clear the site data, or switch browsers or computers, they are gone. So:

- click **Download backup** now and then and keep the file
- to bring your ratings back, open **People and backup** and use **Restore backup**

## Images

The two tab images are in the `imagens/` folder (`peter.jpg` and `miles.jpg`). To swap them, add other images with the same names. To remove them, delete both files and remove the `<img>` tags from `index.html`.

## Notes

- The English suit names are the original ones and the Portuguese names are the in-game ones. The color variations were gathered from guides and the game, so some may be wrong or out of order. If you find a mistake, open an issue or a pull request.
- Other languages are welcome. The interface texts live in the `textos` object in `index.html`. Suit names in other languages fall back to English, so if you play the game in another language, feel free to help with the official names.
- The New Game+ variations (Peter's Black, Symbiote and Anti-Venom suits) are shown by the Ultimate Level that unlocks them, because their color names were not checked.
- Suits added in future game updates have to be added by hand to the list in `index.html`.

## Tech

Plain HTML, CSS and JavaScript in a single file. Nothing to install.

## Rights and usage

This is a fan project, made for fun and personal use. It is **not official** and has no connection with, approval from or sponsorship by Marvel, Sony Interactive Entertainment or Insomniac Games.

- **Marvel's Spider-Man 2**, Spider-Man, Peter Parker, Miles Morales, the names and look of the suits, and all characters and elements of the game belong to their respective owners: Marvel, Sony Interactive Entertainment and Insomniac Games. All rights reserved to them.
- The two images in the `imagens/` folder are in-game screenshots taken by the author of this project. The artwork of the characters still belongs to the original owners.
- This project is non-profit and sells nothing. Do not use this project, or the images, to make money or to pretend it is an official product.
- If you own any rights and want something removed, open an issue in this repository and I will take it down as soon as possible.
- The code (HTML, CSS and JavaScript) is under the MIT license, described in the `LICENSE` file. That license covers **the code only** and gives no rights over the game, the characters, the suits or the images.
