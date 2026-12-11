# Powder line

A 3D skiing and snowboarding game that runs in the browser: one HTML file, built with [three.js](https://threejs.org/).

Carve down long alpine runs, hit kickers, rails and boxes, and land spins, flips, corks and grabs. Every trick earns money, which you spend in the shop on faster wax, better skis and snowboards, and new mountains.

## Play

Open `index.html` in a modern browser. It needs an internet connection the first time, to load three.js and the fonts from a CDN.

## Controls

| Keys | On the snow | In the air |
| --- | --- | --- |
| `A` `D` / `←` `→` | Carve | Spin |
| `W` / `↑` | Tuck for speed | Front flip |
| `S` / `↓` | Brake | Back flip |
| `Q` `E` | | Roll sideways (cartwheels, corks) |
| `Space` | Hold to load, release to pop | |
| `J` `K` `L` `U` `I` `O` | | Six grabs |
| `C` / `R` / `P` | Helmet cam / restart / pause | |

On rails and boxes, hold `A`/`D` to slide sideways and `W`/`S` to press, and pop off with `Space`. Phones and tablets get on-screen touch buttons.

## Features

- Four maps: Alpine Valley, Golden Hour Park, Backcountry Bowl and Midnight Glacier
- Kickers in four sizes, plus rails and boxes on every map
- Trick naming and scoring with combos, switch tricks, and doubles and triples
- Shop with speed upgrades and five ski and five snowboard models, each with its own stats
- Chase cam and helmet cam, snow spray, tracks in the snow, wind and edge sounds
- Online player accounts (Firebase) with a username and password, so players can sign in on any device. If the online server can't be reached, accounts are saved in the browser instead
- An owner-only admin panel that lists every player. It can give or take money, gear and maps (players get a message about it), ban or unban, reset and delete accounts

## Firebase setup

Accounts are stored in Cloud Firestore. Copy `firestore.rules` into **Firestore Database → Rules** in the Firebase console and click **Publish**. **Authentication → Email/Password** must be switched on.
