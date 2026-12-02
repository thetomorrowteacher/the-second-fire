# The Second Fire

Interactive professional learning on AI and mindful innovation.
A Tomorrow Teacher production for American School of Bangkok Green Valley.

## Pages

- `index.html`: the phone page. Participants scan once, enter their first name, and stay in for the whole session.
- `spark.html`: 10–15 minute version (host screen).
- `keynote.html`: 20–30 minute version (host screen).
- `workshop.html`: 45–60 minute version (host screen).
- `intro.mp3`: looping intro music. It plays from "Light the fire" and fades when you leave the lobby. Press M to play or fade it.
- `asb-crest.png`: the ASBGV crest.

## Running a session

1. Open a deck on the presenting laptop. The start screen shows the QR code and room code.
2. Click **Light the fire**. Slide 2 (the lobby) shows the QR code again while people join.
3. Present with the arrow keys or the space bar. Phones follow the deck, reconnect on their own, and light up when it's their turn.

Keys: N speaker notes · S sound · F full screen · B blackout · M intro music · Shift+G regroup hearths · Shift+R new room code (clears that session's responses).

## How participants become part of the story

- **Light your ember (Act I):** each tap sends a named ember into the fire, and the fire grows with the room.
- **You were in the story (after the reveal):** the room's own words, embers and village votes are read back to them. Each phone shows that person's own word and village.
- **The reveal:** every phone turns blue and vibrates.

## Adaptive Schools strategies run by the phones

| Strategy | Where | Versions |
|---|---|---|
| Inclusion | Lobby word cloud | All |
| Mix-Freeze-Pair | Partners across villages | Workshop |
| Paired Verbal Fluency | A and B speak in turn, switched at halfway | Workshop |
| Grouping into hearths | Groups of four, mixed across villages | Workshop |
| First Turn/Last Turn | On the seven traits, with turn order on each phone | Keynote, Workshop |
| Assumptions Wall | Anonymous assumptions about AI and cheating | Keynote, Workshop |
| Spend a Buck | Four quarters across seven ways of thinking | Keynote, Workshop |
| Card Stack and Shuffle | Evidence-of-thinking cards dealt to colleagues | Workshop |
| Text Rendering | One word from the ASBGV mission | Keynote, Workshop |
| Matchbook Definition | "A mindful innovator is…" in twelve words | Keynote, Workshop |

## Research Meditation thread

The four RM moves are marked on slides and on phones as they happen: Pause, Notice, Question, Reflect. The Keeper's Practice slide names them in familiar lesson terms, and the Portrait slide presents the six RM attributes (Present, Accountable, Objective, Responsive, Adaptable, Wise). Research Meditation (ME 101 and ME 102) is the work of Ajarn Hartanto Gunawan and Ms Gift, taught at ASBGV since 2012. The names of the four moves are ASB-authored.

## How it works

Static pages on GitHub Pages. Live messages travel over Supabase Realtime broadcast channels named `secondfire-<CODE>`. Nothing is written to a database. The host laptop keeps responses in its browser's local storage, so a refresh keeps the room.
