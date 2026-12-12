# Mancala

A two-player Mancala game in plain JavaScript, HTML, and CSS.

**Play it live:** https://jonahmallard.github.io/Mancala/

## How to play

When it is your turn, click a pocket to "grab" each stone in that pocket and
then place one into each pocket around the board counter-clockwise. There are
two larger pockets called "Mancalas" on either side of the game board; these
are used to store each player's points. Place one stone in the pocket to your
right every time you are placing stones around the board. You will skip the
other player's Mancala anytime you make your way around to that side of the
board. The game ends when one of the players has no more stones on their side
of the board. The player with the most stones in their Mancala at the end of
the game wins!

The **Reset** button starts a new game.

## Run it locally

No install or build step — it's a static page.

```sh
git clone https://github.com/Jonahmallard/Mancala.git
cd Mancala
```

Then open `index.html` in your browser. If you prefer a local server:

```sh
python3 -m http.server 8000
```

and open http://localhost:8000.

## Technologies used

JavaScript, HTML, CSS

- `index.html` — the board (six pockets per player plus the two Mancalas)
- `js/main.js` — game state and stone-sowing rules
- `css/main.css` — styling

## Screenshots

![Mancala](screenshots/mancala.png)
