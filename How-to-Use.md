# How to Use the Tutor

## First time

Open **Cards** and click **Load sample card** — a synthetic practice card so you can explore without typing a real NMJL card. Or import a card's JSON, or type one by hand: each hand is one line of the [[The-Card-DSL|card DSL]], and the editor shows it as real tiles while you type. Mark a card **active** and every page uses it.

![Cards](https://raw.githubusercontent.com/wiki/JRAdams472/mahjong-tutor/shots/cards.png)

The editor validates as you go: tile counts, parse errors, and a live preview of each group.

![Card editor](https://raw.githubusercontent.com/wiki/JRAdams472/mahjong-tutor/shots/card-editor.png)

## A game

**Play** starts a table against three bots. The coach sits on the right and tells you your best target hands, what to pass or discard, and when an opponent's exposures hint at what they want. During Charleston, pick three unwanted tiles each stage; when in doubt, pass the coach's suggestion.

![Table](https://raw.githubusercontent.com/wiki/JRAdams472/mahjong-tutor/shots/play-game.png)

Missed a call or threw a live tile? The notes under the coach flag it. When the hand ends, a review panel replays the game log — coaching stays hidden in multiplayer for fairness.

New to the game? The **Rules** page explains tiles, the Charleston, pungs/kongs/quints, jokers, and winning — the coach's advice makes a lot more sense once you know why it wants you to pass three tiles to the right.

![Rules](https://raw.githubusercontent.com/wiki/JRAdams472/mahjong-tutor/shots/rules.png)

## Between games

- **Analyze** — paste any rack to see its best fits and per-tile discard grades.
- **Drills** — quick reps: pick the right pass or discard on a random rack.
- **Lobby** — a LAN room for up to four people; bots fill empty seats.
- **Stats** — wins and recent games, persisted across restarts.
- **Save** — name a save mid-game and resume it later from the Play screen.

![Analyzer](https://raw.githubusercontent.com/wiki/JRAdams472/mahjong-tutor/shots/analyze.png)

## The extras

Ask the coach in plain language (Ollama) or have it spoken aloud (Piper) — both run behind the `--profile ai` compose profile; see [[Extras]].
