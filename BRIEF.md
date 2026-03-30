# Wellness & Lifestyle App — Klikbare Demo

## Doel
Een klikbare HTML/CSS/JS demo die eruitziet als een native iOS/Android wellness app.
Dit is GEEN werkende app — het is een interactieve mockup om mee te sturen bij een freelance pitch.
Het moet er PROFESSIONEEL en MOOI uitzien. Dit moet de opdrachtgever overtuigen.

## Technisch
- Pure HTML + CSS + vanilla JavaScript (geen framework nodig)
- Enkele index.html met meerdere "schermen" (toon/verberg met JS)
- Mobile-first design (375px breed, maar responsive)
- PWA manifest zodat het op een homescreen gezet kan worden
- Mooie animaties/transities tussen schermen

## App Concept: "Serenity"
Een wellness app die gebruikers helpt met dagelijkse ontspanning en mindfulness.

## Schermen te bouwen

### 1. Onboarding / Welcome (eerste scherm)
- Mooie gradient achtergrond (zacht paars/roze/blauw)
- App naam "Serenity" met een lotus/zen icoon
- Tagline: "Jouw dagelijkse moment van rust"
- "Begin je reis" button

### 2. Home Dashboard
- Begroeting: "Goedemiddag" (tijdsafhankelijk)
- Dagelijkse affirmatie kaart (mooi gestyled, met soft gradient)
- Quick actions: Meditatie, Ademhaling, Yoga, Journaal
- Streak counter: "🔥 5 dagen op rij"
- Progress ring (hoe ver je vandaag bent)

### 3. Meditatie Scherm
- Timer cirkel (mooi geanimeerd)
- Keuze: 5 min, 10 min, 15 min, 20 min
- Achtergrondgeluid opties (iconen): Regen, Oceaan, Bos, Stilte
- Play/Pause button (groot, centered)
- Mooie rustige achtergrond

### 4. Ademhaling Oefening
- Geanimeerde cirkel die groeit/krimpt
- "Adem in... Adem uit..." tekst
- 4-7-8 ademhalingspatroon
- Zachte pulserende animatie
- Dit scherm moet ECHT werken — de animatie moet lopen

### 5. Yoga / Oefeningen
- Lijst met oefeningen (kaarten met iconen)
- Categorieën: Ochtend, Avond, Stress Relief, Flexibiliteit
- Per oefening: naam, duur, moeilijkheidsgraad
- Mooie kaart layout

### 6. Dagboek / Journaal
- "Hoe voel je je vandaag?" met emoji keuze (😊 😐 😔 😤 😴)
- Tekstveld voor gedachten
- Eerdere entries (dummy data)
- Mooie kalender/tijdlijn view

### 7. Profiel / Instellingen
- Avatar placeholder
- Statistieken: Totale minuten, Langste streak, Sessies deze week
- Herinneringen instelling
- Thema keuze (licht/donker)

### Bottom Navigation
- Home, Meditatie, Ademhaling, Journaal, Profiel
- Iconen (gebruik emoji of CSS iconen, GEEN externe icon libraries)
- Active state styling

## Design Richtlijnen
- **Kleuren:** Zachte pasteltinten — paars (#7C3AED), roze (#EC4899), blauw (#3B82F6), met veel wit/lichtgrijs
- **Font:** System font stack (-apple-system, etc.)
- **Hoeken:** Veel border-radius (16px+ voor kaarten)
- **Schaduwen:** Subtiele box-shadows voor diepte
- **Animaties:** Smooth transitions (300ms ease), hover/tap feedback
- **Spacing:** Ruim, luchtig, veel whitespace
- **Vibe:** Calm, peaceful, premium feel

## Belangrijk
- GEEN externe CDN links (geen Tailwind CDN, geen Google Fonts CDN)
- Alles inline of in dezelfde HTML file
- Moet werken zonder internet (lokaal openen moet werken)
- iPhone frame look: rounded corners, status bar mockup bovenaan
- De ademhaling animatie MOET echt werken (expanderende cirkel)
- Smooth page transitions (slide left/right)

## Na afronding
Run: openclaw system event --text "Done: Wellness demo (Serenity) klaar" --mode now
