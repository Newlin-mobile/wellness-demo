# Build: Wellness & Lifestyle App Demo

Build een **single-page HTML demo** (geen framework, pure HTML/CSS/JS) van een wellness app die indruk maakt als portfolio demo.

## Deliverable
Eén bestand: `index.html` (alles inline - CSS + JS + HTML in één file)

## Design
- Warm, rustig design (zachte kleuren: lila #7c3aed, roze #ec4899, wit/crème achtergrond)
- Responsive (mobile-first, max 480px breed voor app feel)
- App-achtig (telefoon frame als wrapper op desktop)
- Gebruik Unicode emoji als icons

## Inhoud/Functionaliteit

### Bottom Navigation (4 tabs)
- 🏠 Home (actief)
- 🧘 Mediteren  
- 🌟 Yoga
- 💫 Affirmaties

### TAB 1: Home
- Welkomstbericht: "Goedemorgen, [naam]! 🌸"
- Streak counter: "7 dagen streak 🔥"
- Vandaag's affirmatie (groot, uitnodigend)
- Quick actions: "Start meditatie" / "Yoga van vandaag"
- Voortgangsring (cirkel, 70% ingevuld)

### TAB 2: Mediteren
- Timer display (MM:SS formaat)
- Start/Pause/Reset buttons
- Werkende countdown timer (JS) - 5 minuten default
- Ademhaling guide: animerend cirkel die in/uitademt (CSS animation)
- Achtergrond geluid selectie (UI only, geen audio nodig): Natuur / Regen / Stilte

### TAB 3: Yoga
- 3 oefeningen als kaarten:
  1. "Berghouding (Tadasana)" - 30 sec - 🧘
  2. "Neerwaartse Hond" - 60 sec - 🐕  
  3. "Kindhouding (Balasana)" - 45 sec - 🌿
- Klik op kaart → toon instructies + timer voor die oefening
- Simpele instructietekst per oefening

### TAB 4: Affirmaties
- 5 affirmaties als swipeable cards (klik/tap voor volgende):
  1. "Ik ben sterk genoeg voor alles wat vandaag op mijn pad komt"
  2. "Mijn rust is mijn kracht"
  3. "Elke dag groei ik een stap verder"
  4. "Ik kies voor vrede in mijn gedachten"
  5. "Ik ben precies waar ik moet zijn"
- Hart/favoriet button per affirmatie
- Swipe animatie of fade transitie

## Animaties
- Ademhalingscirkel pulseert (CSS keyframe animation)
- Tab switch transitie (fade)
- Timer countdown werkt echt

## Footer/CTA (klein, onderaan app)
"Wil je maandelijkse content updates? €49/mnd"

