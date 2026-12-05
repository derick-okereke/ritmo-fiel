# Day flashcard spec

## Behaviour
- The calendar is a 7-column grid (Mon to Sun), December 2026, starting Tuesday Dec 1.
- Days with an event are coloured buttons. Empty days are muted and not clickable.
- Tapping or clicking an event day opens a **flashcard overlay on the same page**. No navigation, no new URL required (a `#dec-16` hash is a nice extra so cards can be shared).
- The card closes with the × button, a tap outside, or Escape.
- Focus moves into the card on open and returns to the day on close. Cards are keyboard reachable (the days are `<button>` elements).
- Past days fade to 40%. Today gets a cream outline.

## Card contents
1. Type tag (coloured pill), e.g. SLEEPOVER
2. Title in the headline font
3. Day, date and time
4. Venue
5. GAMES chips (if any)
6. BRING chips (if any)
7. One line of note (optional)

## Special cases
- Dec 30: one card covering Match day 2 and Sleepover 2, both marked `*`, with "* Awaiting confirmation".
- Dec 24: Lovely Conversations, with the note "The 25th is a free day".
- Dec 25: not clickable. Label it FREE.
- Fridays 4, 11, 18: show a small 12PM badge and the label LOVELY. Optionally make these clickable to show the Lovely Conversations card.
- Any TBC value shows as "Venue TBC". Never leave it blank.

## Data source
Read everything from `events.json`. Changing the file should update the calendar and cards with no code changes, because dates will keep changing as things are confirmed.
