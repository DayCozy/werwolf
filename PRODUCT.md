# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Two audiences, equally important:

- **Moderator (Spielleitung):** one person who sets up the round (player count, roles, names), shows a QR code to each player in turn, then runs the game from their phone: night order with read-aloud lines, who is alive, win check.
- **Players:** scan the moderator's QR code with their own phone camera and get a private role card (role, team, what to do, what to watch out for, how to win, rules for all).

Played in mixed settings: friends at home in the evening (dim light) as well as school classes, youth groups and camps (bright rooms, many players, up to 24).

## Product Purpose

Replace physical Werwolf role cards and the moderator's cheat sheet with phones. Roles are shuffled with crypto-grade randomness and handed out via one QR code per player; nobody needs to install anything or create an account. Success: a round is set up and every player knows their role within a few minutes, and the moderator never loses track during the night.

## Positioning

No server, no accounts, no app install: the role is encoded in the link itself (`#w…` hash), so the player's phone needs only the camera and a browser. One HTML file hosted on GitHub Pages.

## Operating Context

- Moderator holds the phone at arm's length to let a player scan, then reads night instructions aloud in a quiet room with everyone's eyes closed.
- Players look at their screen secretly, often shielding it; the card starts covered and reveals on tap.
- Game state persists in localStorage on the moderator's phone; the screen is kept awake (Wake Lock).

## Capabilities and Constraints

- Roles: Werwolf, Dorfbewohner, Seherin, Hexe, Jäger, Amor, Beschützer. Recommended setup per player count (4–24).
- Three moderator views: Rollen (setup), Verteilen (QR per player, peek, copy link), Spiel (counts, night order Nacht 1 / Folgenächte, seat list with alive/out toggle, end game).
- Player view: covered card → tap to reveal → role card with sections.
- Language: German only. Terminology as in the app (Moderator, Spielleitung, Dorf, Werwölfe, Nacht, raus/lebt).
- Hosting: GitHub Pages repo DayCozy/werwolf, deployed from `index.html`. External deps: Google Fonts, qrcode-generator from cdnjs.

## Brand Commitments

- Name: **Werwolf**.
- Icon: crescent moon with claw marks (`icon.svg`, `apple-touch-icon.png`) stays.
- The owner explicitly does not want the app to look AI-generated. Named offenders in the previous look: gold-on-night-blue with a fantasy serif, everything stacked in identical rounded boxes, glows, shimmer and gradients.

## Evidence on Hand

All role texts, read-aloud lines and rules are real content in `index.html`. No testimonials, no user data, nothing else to cite.

## Product Principles

1. Secrecy first: nothing on a screen may leak a role to someone glancing over.
2. Readable at arm's length, in a dark living room and a bright classroom alike.
3. The moderator never has to think about the tool during the night; the night order is the script.
4. Zero setup for players: scan, tap, read.

## Accessibility & Inclusion

Mixed ages (school classes). Large tap targets, high contrast, honours reduced motion.
