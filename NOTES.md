# ByRobbe (Rooijakkers Digital)

Open `index.html` in any browser. Geen build, geen dependencies.

## Ontwerp: de marktkraam

Het visuele systeem (kleuren, lettertypes, componenten, regels) staat in
`DESIGN.md`. Alle kleuren en maten staan als CSS-variabelen bovenaan
`index.html`. De lettertypes (Schibsted Grotesk en Shantell Sans) staan zelf
gehost in `assets/fonts/`, dus er gaat geen verzoek naar Google Fonts.

## Wat nog moet gebeuren (v1)

1. **Formulier.** Het formulier verstuurt via FormSubmit naar
   `robbe.rooijakkers@gmail.com`. Bij de eerste echte inzending moet je de
   activatiemail van FormSubmit bevestigen; daarna komen nieuwe aanvragen
   rechtstreeks binnen.

2. **Drie voorbeeldconcepten afwerken** — loodgieter, kinesist, restaurant.
   Elk krijgt een eigen palet en eigen prioriteit (loodgieter: grote belknop;
   kinesist: online afspraken; restaurant: menukaart + reserveren).
   De bakkerij staat er al volledig in als sjabloon.

3. **Echte gegevens** — ingevuld op twee na:
   - ✅ e-mail `robbe.rooijakkers@gmail.com`, telefoon `+32 487 29 45 02`, regio Limburg
   - ✅ BTW-regel verwijderd (nog geen KBO-inschrijving)
   - ✅ **foto** — `assets/robbe-rooijakkers.jpg`, bijgesneden tot 4:5 (560×700).
     Er staat een lichte warme correctie op via CSS (`filter:saturate(.9) sepia(.12)`
     op `.portrait--photo img`); die ene regel weghalen geeft de originele kleuren.
     De bron was een gecomprimeerde kopie van 1200 px breed — stuur de originele
     foto door als je hem scherper wil op een retina-scherm.
   - ⬜ **ondernemingsnummer** — zodra je bij de KBO ingeschreven bent, moet dit
     wettelijk terug op de site. De footer is de plek; de regel stond er al en is
     nu weg, dus die kan er zo weer in.

4. **Voor livegang** — favicon, `og:image` voor deelbaarheid, en een
   privacyverklaring (verplicht zodra het formulier persoonsgegevens verzamelt, GDPR).

## Bewuste keuzes

- **Geen prijzen.** Het formulier is de conversie: mensen vertellen wat ze willen
  en jij antwoordt met een voorstel op maat.
- **Geen valse klantlogo's of testimonials.** De voorbeelden zijn expliciet
  gelabeld als concept. Zodra je echt werk hebt, vervang je de frames.
- **Geen stockillustraties of AI-getekende mensen.** Alle beeldplekken zijn
  eerlijke placeholders met hun beeldverhouding erop.

## Beweging

Eén moment, in de hero: de stift trekt de streep onder "binnenbrengen" en het
prijskaartje valt op zijn pin. Verder beweegt er niets vanzelf. Met
`prefers-reduced-motion` staat alles meteen op zijn plaats. Het oude
Tweaks-paneel en de licht/donker-knop zijn weg: de kraam staat bij daglicht.
