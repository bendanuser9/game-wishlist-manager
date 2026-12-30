# Game Wishlist Manager

A web app for searching video games and saving the ones you want to a personal wishlist.

<!-- Screenshot: save an image as docs/screenshot.png, then replace the line below with:
![Search results in Game Wishlist Manager](docs/screenshot.png) -->
*Screenshot to be added.*

## What it does

You search for a game by name, and the app shows matching titles with their cover image, rating, and release date. You can add any of them to a wishlist, which is saved in your browser and still there when you come back.

I built this as the final project for a client-side scripting course in December 2025.

## Features

- Search for games by name
- Filter results by genre and platform
- Sort by name, rating, release date, or popularity
- Add and remove wishlist games, with a check for duplicates
- Light and dark mode, remembered between visits

## Built with

- HTML, CSS, and JavaScript, with no frameworks
- [RAWG Video Games Database API](https://rawg.io/apidocs) for game data
- Browser local storage for the wishlist and theme

## How to run it

1. Clone or download this repository.
2. Open `index.html` in a web browser.

There is nothing to install, but searching needs an internet connection. To use your own RAWG API key, change `API_KEY` near the top of `script.js`.

## Credits

Game data and images come from [RAWG](https://rawg.io).
