# Overlay and Phone Display

The header switch (or `#brawl`) opens the advisor: pick hero, then either **Capture game screen + overlay** or
type the three cards. The capture (`getDisplayMedia`) hands frames to a Web Worker that runs the recogniser, so
the page never blocks. The worker paces the loop: it asks the page for a frame, reads it (about 200-300 ms for
the three cards at 2560×1440, the labels and hero bar are read only when a new set of cards is accepted), waits
250 ms and asks again. The pacing lives in the worker because page timers are throttled to once a second (Chrome:
once a minute after five minutes) while the game has the foreground and the tab is hidden, which used to freeze
the advice until an alt-tab; worker timers are not throttled. A read is accepted once two consecutive frames
agree. In Chrome/Edge the same click opens the **always-on-top overlay** (Document Picture-in-Picture) with the
advice, so the game can stay in front: run Deadlock in borderless windowed mode, exclusive fullscreen hides the
overlay. Firefox has no always-on-top web window: the capture and everything else work the same, the **Advice
window** button opens the advice in a plain popup for a second monitor, and the phone display covers the rest.

Picks are read from the screen too: the draft screen's bottom-left inventory grid (two rows of five icons) is
matched against the icon index, and a new entry that was on offer is the card just taken. The grid is the

data: the app publishes the advice (hero, cards, scores, no account data) to a random topic on the public
[ntfy.sh](https://ntfy.sh) service and `public/phone.html` subscribes to it over Server-Sent Events. The topic
is `brawl-<code>`; the code is kept in localStorage while the display is on and dropped when it is turned off.
ntfy.sh's free tier allows 250 messages per IP per day, so the app only publishes states worth showing (the empty
moment between a pick and the next set is skipped while capturing; about one message per card set, 15-20 per
game) and reports a 429 in plain words. Another ntfy server (self-hosted, or a paid ntfy.sh account's) can be
typed into the field under the QR code; it is kept in localStorage `brawl-ntfy` (the browser check points it at
`scripts/mock-ntfy.mjs`). The capture itself keeps working in exclusive fullscreen; only the overlay is
hidden.
