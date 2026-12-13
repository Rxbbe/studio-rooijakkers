---
name: ByRobbe
description: Websites voor lokale zaken in Limburg, verkocht zoals aan een marktkraam.
colors:
  awning: "#0E5A3F"
  awning-top: "#126F4D"
  awning-deep: "#0A4631"
  awning-line: "#1D6B4F"
  on-awning: "#F3F6F1"
  on-awning-soft: "#BFD6C9"
  canvas: "#F3F5F1"
  canvas-2: "#E6EBE4"
  ink: "#121612"
  ink-soft: "#46514A"
  line: "#C9D1C8"
  fluo-yellow: "#F2FF4D"
  fluo-pink: "#FF77B7"
  fluo-orange: "#FF9443"
  kraft: "#D2B288"
  error: "#8A1C14"
typography:
  display:
    fontFamily: "Schibsted Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(34px, 13.2cqi, 92px)"
    fontWeight: 900
    lineHeight: 0.95
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Schibsted Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(36px, 5vw, 64px)"
    fontWeight: 900
    lineHeight: 1
    letterSpacing: "-0.03em"
  marker:
    fontFamily: "Shantell Sans, Comic Neue, cursive"
    fontSize: "26px"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.015em"
  body:
    fontFamily: "Schibsted Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Schibsted Grotesk, Helvetica Neue, Arial, sans-serif"
    fontSize: "12px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "0.1em"
rounded:
  r: "3px"
spacing:
  s1: "4px"
  s2: "8px"
  s3: "16px"
  s4: "24px"
  s5: "40px"
  s6: "64px"
  s7: "96px"
  s8: "136px"
components:
  button-primary:
    backgroundColor: "{colors.fluo-yellow}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r}"
    padding: "0 26px"
    height: "52px"
  button-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.fluo-yellow}"
    rounded: "{rounded.r}"
    padding: "0 26px"
    height: "52px"
  price-card:
    backgroundColor: "{colors.fluo-yellow}"
    textColor: "{colors.ink}"
    typography: "{typography.marker}"
    padding: "22px"
  pick:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r}"
    padding: "0 18px"
    height: "46px"
  input:
    backgroundColor: "#FFFDF8"
    textColor: "{colors.ink}"
    rounded: "{rounded.r}"
    padding: "12px 14px"
    height: "50px"
  ticket:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    padding: "22px"
---

# Design System: ByRobbe

## Overview
**Creative North Star: "De marktkraam"**

The site is Robbe's stall at the Limburg weekly market. You buy from the person who made it, face to face: the awning overhead, the price cards he lettered himself, the order you place at the counter. Everything a visitor needs to trust a one-person studio (a real face, plain promises, one clear way to order) is said in the language of that stall.

Two voices carry it. What Robbe "writes" is set in a marker hand on fluo card; everything factual is printed in a sturdy grotesk. The awning green owns whole regions of the page (hero, steps, footer) instead of appearing as a small accent, and the white awning canvas carries the reading sections between them. The page rejects the agency template: no laptop mockups, no gradient heroes, no equal row of icon cards, no stock people.

**Key Characteristics:**
- Awning green fields with a scalloped, striped valance edge.
- Fluo price cards (yellow, pink, orange, white) lettered in marker, slightly tilted, taped or spiked.
- Printed grotesk at heavy weights for headlines; marker only for Robbe's own words.
- The order slip (kraft paper) is the conversion and the page's close.
- One authored motion moment in the hero; everything else stands still.

## Colors
A committed palette: awning green carries large fields, fluo cards carry the promises, kraft carries the order.

### Primary
- **Awning green** (#0E5A3F): hero, steps band, page shade under the awning. The hero is flat; stripes belong to the valance only.
- **Awning top** (#126F4D): the sticky nav and the green stripes of the valance, a step lighter than the shade below.
- **Awning deep** (#0A4631): footer.

### Secondary
- **Fluo yellow** (#F2FF4D): price cards, primary buttons, the underline and highlights, text selection. On green it is also the accent text colour.
- **Fluo pink** (#FF77B7) and **fluo orange** (#FF9443): other price cards on the table. Never used for text or buttons.

### Neutral
- **Canvas** (#F3F5F1): page ground for reading sections, valance white stripes, tickets.
- **Ink** (#121612) and **ink soft** (#46514A): text on canvas. On green, soft text is the green-tinted #BFD6C9, never grey.
- **Kraft** (#D2B288): the order slip only. Secondary text on kraft uses the brown #4A3A20 or #4E3D22.

### Named Rules
**The Shade Rule.** Green is a field, not an accent: it fills whole sections edge to edge or it is not used.
**The Card Rule.** Fluo colours only ever appear as card stock or as the primary action; they never tint text on canvas.

## Typography
**Print font:** Schibsted Grotesk (self-hosted variable, 400–900). Sturdy, newspaper-born, carries every fact.
**Marker font:** Shantell Sans (self-hosted variable, 300–800). Reads as Robbe's own handwriting in marker.

### Hierarchy
- **Display** (900, 13.2% of its column, 34–92px, line-height .95, -0.035em): the hero headline only. It scales with its own column so the longest word always fits.
- **Headline** (900, clamp 36–64px, line-height 1, -0.03em): section headings; the second half of a heading may switch to marker at .86em.
- **Marker title** (700–800, 24–38px): card titles, "Wat mag het zijn?", signature, small asides.
- **Body** (400, 17px, line-height 1.6, measure about 34em): all running text.
- **Label** (700, 11.5–13px, +0.08–0.1em, uppercase): ticket tags and the slip's small print only.

## Layout
Single column container of 1180px max (`min(1180px, 100% - 40px)`, 32px gutter on phones). Sections breathe on a 136px rhythm (96px on phones). Hero is a two-column grid (1.15fr / .85fr) that stacks below 860px; "Wat je krijgt" is a sticky heading column beside a six-column card table; steps are four tickets in a row, two below 1020px, one below 640px; contact is aside plus slip. Breakpoints: 1020px, 860px, 640px, 380px.

## Elevation & Depth
Objects on the stall have real, soft shadows; the page itself is flat.

**Shadow Vocabulary**
- Card: `0 1px 1px rgba(0,0,0,.15), 0 14px 24px -14px rgba(0,0,0,.55)`: price cards on the table.
- Photo: `0 2px 3px rgba(0,0,0,.2), 0 24px 40px -18px rgba(0,0,0,.6)`: the polaroid.
- Button: `0 2px 0 rgba(0,0,0,.25), 0 10px 22px -12px rgba(0,0,0,.55)`, lifting on hover.
- Slip: `0 1px 2px rgba(0,0,0,.18), 0 30px 50px -30px rgba(0,0,0,.55)`.

## Shapes
Almost square: 2–3px corners everywhere. Shapes come from the market itself: scalloped valance, tickets with punched half-holes on both sides and a dashed tear line, a serrated torn top edge on the kraft slip, tape strips on cards, a wire spike under the hero card. Cards tilt between -1.4° and 1.8°.

## Components
- **Valance:** striped awning-top and canvas bands, 44px per stripe, each ending in a half-circle scallop. Hangs under the nav and opens the steps band.
- **Price card:** fluo stock, marker title, printed small text; on the table each carries one promise and nothing else.
- **Pick chips (hero):** canvas buttons that tick the matching option in the slip and jump to it. Hover turns them yellow with a slight tilt.
- **Ticket:** canvas, big marker numeral in green, small uppercase tag, dashed tear line, punched sides.
- **Buttons:** yellow with ink border (primary), ink with yellow text (submit). Hover lifts 2px; active presses 1px; disabled is 60% opacity.
- **Inputs and chips on the slip:** off-white with 2px ink border; focus is a yellow ring outlined in ink; errors show a dark red border plus a message under the field that names the fix. Checked chips turn yellow with an ink tick box.

## Do's and Don'ts
### Do:
- **Do** let awning green fill whole sections and keep text on it in #F3F6F1 or #BFD6C9.
- **Do** keep marker type for Robbe's own words and card titles, and print every fact.
- **Do** keep real material only: Robbe's photo, real contact details, labelled concepts once example work returns.
- **Do** keep motion to the hero moment (marker underline drawing, card dropping onto its spike) with ease-out curves, no bounce, and respect reduced motion.
### Don't:
- **Don't** add eyebrows or kicker labels above headings.
- **Don't** use fluo colours as text on canvas or as small accents scattered around.
- **Don't** add stock photos, invented reviews, client logos or numbers that are not true.
- **Don't** add scroll-triggered fades to every section.
