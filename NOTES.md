# ByRobbe

Open `index.html` in any browser. Geen build, geen dependencies.

## Ontwerp: het bouwplan

De site is één tekenblad: ivoor papier in een fijn espresso kader, met
rasterverwijzingen A–D bovenaan en rijnummers langs de linkerrand, een
titelhoek met het aanbod, een bestek van zeven punten, één espresso
blauwdrukveld voor de werkwijze en het formulier als ingevuld aanvraagblad.
Terracotta is het rode potlood: het sleutelwoord, de knoppen, de nummers.
Het visuele systeem staat in `DESIGN.md`. Alle kleuren en maten staan als
CSS-variabelen bovenaan `index.html`. De lettertypes (Source Serif 4 en
Albert Sans) staan zelf gehost in `assets/fonts/`.

## Wat nog moet gebeuren (v1)

1. **Formulier.** Het formulier verstuurt via FormSubmit naar
   `robbe.rooijakkers@gmail.com`. Bij de eerste echte inzending moet je de
   activatiemail van FormSubmit bevestigen; daarna komen nieuwe aanvragen
   rechtstreeks binnen.

2. **Drie voorbeeldconcepten afwerken** — loodgieter, kinesist, restaurant.
   Elk krijgt een eigen palet en eigen prioriteit (loodgieter: grote belknop;
   kinesist: online afspraken; restaurant: menukaart + reserveren).
   De bakkerij staat er al volledig in als sjabloon.

3. **Echte gegevens** — bijna volledig:
   - ✅ e-mail `robbe.rooijakkers@gmail.com`, telefoon `+32 487 29 45 02`, regio Limburg
   - ✅ **foto** — `assets/robbe-rooijakkers.jpg`: portret in bruin pak (december 2026),
     bijgesneden tot 4:5 en verkleind naar 720×900 (scherp op retina, ±85 KB).
     Geen kleurfilter erop.
   - ✅ **ondernemingsnummer** BE 1046.223.687 staat in de footer en in de privacyverklaring.
   - ✅ **adres** — op Robbes vraag staat enkel "Hamont-Achel" op de site (privacyverklaring en footer).
     De wet (WER art. XII.6) vraagt strikt genomen het volledige adres.

4. **Livegang** — favicon, `og:image`, privacyverklaring (`/privacy`), SEO-tags,
   JSON-LD, `robots.txt`, `sitemap.xml` en `site.webmanifest` staan erin.
   `vercel.json` zet nette URL's (`/privacy`) en beveiligingsheaders;
   `.vercelignore` houdt werkbestanden (`.claude`, `.impeccable`, `*.md`) van de live site.
   De iconen en de deelafbeelding zijn gegenereerd uit het logo en de foto
   (`assets/icons/`, `assets/og-image.jpg`).

## Bewuste keuzes

- **Prijzen staan op de site** (sectie `#prijzen`, december 2026): twee pakketten,
  Standaard (€1.000 + €400/jaar) en Pro (vanaf €1.800, tot €2.500, + €700/jaar),
  plus losse extra's. Alles excl. btw. "Kies ..." zet het pakket in het
  formulier (veld `pakket`); het formulier blijft de conversie.
- **Geen valse klantlogo's of testimonials.** De voorbeelden zijn expliciet
  gelabeld als concept. Zodra je echt werk hebt, vervang je de frames.
- **Geen stockillustraties of AI-getekende mensen.** Alle beeldplekken zijn
  eerlijke placeholders met hun beeldverhouding erop.

## Beweging

De bewegingslaag komt uit de taste-skill (`assets/motion`, `assets/moments`,
MIT-licentie in `assets/motion/LICENSE-taste-skill`): de hero komt één keer
binnen (de kop rijst regel per regel op, de rest volgt), je portret ontwikkelt
als een afdruk, en het rode potlood trekt de streep onder "binnenbrengen" en de
maatlijnen rond de foto. Knoppen stappen omhoog en zakken in bij een klik,
links trekken hun onderlijn. Met `prefers-reduced-motion` staat alles meteen
op zijn plaats.
