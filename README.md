# 🏝️ Cozy Island Match

A relaxing match-three puzzle game with a cozy island look, 90-second rounds, 3 hearts, and a 1-up every 5,000 bells. Music and sound effects are generated live in your browser.

[🎮 Play It Here! 🎮](https://jgreene510.github.io/Cozy-Island-Match/)

| Title screen | Gameplay | Round clear |
|---|---|---|
| ![Title](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/01-title.png) | ![Gameplay](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/03-gameplay-10x10.png) | ![Round clear](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/05-round-clear.png) |

| Dark mode |
|---|
| ![Dark mode title](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/08-title-dark.png) |

| Tablet | Desktop (night mode, 12×12) |
|---|---|
| ![Tablet](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/07-tablet-10x10.png) | ![Desktop](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/06-desktop-12x12-night.png) |

## Features
- Three board sizes: 8×8, 10×10 and 12×12
- 90-second rounds with growing bell goals
- 3 hearts, plus a 1-up every 5,000 total bells
- Pause button (also Esc or P), and the game pauses itself when you switch away
- Power-up tiles from the very first round: bomb, clock, star, wind, bell bag and freeze
- Passwords: a 12-character code (like `91C8-BF01-6D90`) lets you pick up at the round you left off
- A remembered high score for each board size (saved on the player's own device)
- Procedurally generated music and sound effects (no audio files)
- Works on phones, tablets and desktops
- A different animated sky every time you launch: sunny with sun rays, blossom spring, falling autumn leaves, snow, or a rainy storm (and a moonlit night in dark mode)
- Light and dark modes, with an on-screen toggle (it follows your device setting until you pick one)

## Power-ups
Some tiles carry a badge. Match one to set it off. They appear from the first round, and a quick tip screen explains them the first time you play.

![Power-up tiles](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/15-power-ups.png)

See [HOW_TO_PLAY.md](HOW_TO_PLAY.md) for what each one does.

## Passwords
Clear a round, pause, or reach game over and the game shows a 12-character password. Enter it from the title screen to continue from that round.

![Enter password](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/16-enter-password.png)

## Weather
Each launch picks a new season. Rays, petals, leaves, snow and rain all animate behind the game. (If your device has "reduce motion" turned on, the sky moves more slowly and skips the lightning flashes, but it still animates.)

| Summer | Spring | Autumn | Winter | Storm |
|---|---|---|---|---|
| ![Summer](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/09-weather-summer.png) | ![Spring](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/10-weather-spring.png) | ![Autumn](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/11-weather-autumn.png) | ![Winter](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/12-weather-winter.png) | ![Storm](https://raw.githubusercontent.com/JGreene510/Cozy-Island-Match/main/screenshots/13-weather-storm.png) |

Want to see a specific one? Add it to the link, for example `https://jgreene510.github.io/Cozy-Island-Match/#winter` (also `#summer`, `#spring`, `#autumn`, `#storm`).

## How to play
See [HOW_TO_PLAY.md](HOW_TO_PLAY.md), or open the in-game page [about.html](about.html).

## Run it locally
Download the project and double-click `index.html`. That's it. No build step and no dependencies. (Fonts load from Google Fonts when online and fall back gracefully offline.)

## Files
| File | What it is |
|---|---|
| `index.html` | The entire game (HTML, CSS and JavaScript in one file) |
| `about.html` | About and how-to-play page |
| `HOW_TO_PLAY.md` | How to play, in Markdown |
| `screenshots/` | Images used in this README |
| `LICENSE` | MIT License |

## Credits
Made with AI, Directed by John Greene, Dedicated to DBG.

This is an independent project inspired by the match-three genre and the cozy feel of island-life games. It is not affiliated with or endorsed by Nintendo or King.

## License
MIT. See [LICENSE](LICENSE).
