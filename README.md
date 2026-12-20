# Pile Rush

A fast real-time card game for 2–6 players on phones (iPhone and Android) or computers. Everyone plays at the same time, racing to build shared center piles from 1 to 10 and to empty their own 10-card stash first.

It's a single static web page. There's no server and no accounts: phones connect directly to each other over WebRTC using [PeerJS](https://peerjs.com) and its free public connection broker.

## Play

1. Open the GitHub Pages link on both phones.
2. One person taps **Create a game** and shares the 4-letter code, or taps **Copy invite link**.
3. The other taps **Join** and enters the code.
4. The host taps **Deal the cards**.

Tip: use **Add to Home Screen** (Safari share menu on iPhone, Chrome menu on Android) to get it full screen like an app.

There's also a **Play vs bots** mode that works offline.

## Rules

- Each player has 40 cards: four suits (sun, wave, leaf, berry) numbered 1–10. Ten go into your **stash**, a **row** of cards lies face up (5 cards with 2 players, 4 with 3, 3 with 4 or more), and the rest is your **hand**.
- There are no turns. Tap a card to play it: a 1 starts a new pile, and any other card goes on the pile of the same suit that's one lower.
- You can play the top of your stash, any row card, or the top face-up card from your hand. Tap your hand to flip 3 cards.
- When a row card is played, your top stash card fills the gap.
- If nobody plays for 8 seconds, everyone's top stash card moves to the bottom.
- The round ends the moment someone empties their stash. Score +1 for each card you played, −2 for each card left in your stash.

## Notes

- The person who creates the game is the host. If the host closes the app or locks their phone for long, the game ends.
- Files: `index.html` (the whole game), `peerjs.min.js` (PeerJS 1.5.5, MIT licence), plus icons and a web app manifest.
- For local testing against your own PeerJS server: `index.html?ps=127.0.0.1:9000`.
