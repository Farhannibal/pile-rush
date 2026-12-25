# Pile Rush

A fast real-time card game for 2–6 players on phones (iPhone and Android) or computers. Everyone plays at the same time, racing to build shared center piles from 1 to 10 and to empty their own 10-card stash first.

It's a single static web page with no accounts and no server of its own. Phones talk through a free public MQTT relay over secure WebSockets (EMQX's public broker, with HiveMQ's as a fallback), using [MQTT.js](https://github.com/mqttjs/MQTT.js). Each phone only makes an outgoing connection, so it works on mobile data and most Wi-Fi. Game messages carry only nicknames and card plays, but public relays are public: don't put anything private in your nickname.

## Play

1. Open the GitHub Pages link on both phones.
2. One person taps **Create a game** and shares the 4-letter code, or taps **Copy invite link**.
3. The other taps **Join** and enters the code.
4. The host taps **Deal the cards**.

Tip: use **Add to Home Screen** (Safari share menu on iPhone, Chrome menu on Android) to get it full screen like an app.

There's also a **Play vs bots** mode that works offline.

## Rules

- Each player has 40 cards: four teams (Red Sticks, Blue Blades, Green Pucks, Gold Whistles) numbered 1–10. Ten go into your **stash**, a **row** lies face up (5 cards with 2 players, 4 with 3, 3 with 4 or more), and the rest is your **hand**.
- There are no turns. Tap a card to play it: a 1 starts a new pile, and any other card goes on the pile of the same team that's one lower.
- You can play the top of your stash, any row card, or the top face-up card from your hand. Tap your hand to flip 3 cards.
- When a row card is played, your top stash card fills the gap.
- **Penalty box:** tapping a card no pile needs locks you out for 2 seconds, rising to 5 if you keep doing it. Being beaten to a pile is not penalised.
- If nobody plays for 8 seconds, everyone's top stash card moves to the bottom.
- A **period** ends the moment someone empties their stash. Score +1 for each card you played, −2 for each card left in your stash.
- A match is 1, 3 or 5 periods (the host chooses). Highest total wins; a tie goes to overtime.

## Notes

- The person who creates the game is the host. If the host closes the app or locks their phone for long, the game ends.
- Both phones need the same version (shown at the bottom of the start screen).
- The players and teams on the cards are original drawings, inline in `index.html`.
- Files: `index.html` (the whole game), `mqtt.min.js` (MQTT.js 5.17.0, MIT licence), plus icons and a web app manifest.
- To use your own MQTT broker: `index.html?mq=wss://your-broker:port/mqtt`.
