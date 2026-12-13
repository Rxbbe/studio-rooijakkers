---
name: ByRobbe
description: Websites voor lokale zaken in Limburg, verkocht zoals aan een marktkraam.
colors:
  espresso: "#1E1B18"
  espresso-deep: "#151310"
  espresso-line: "#3A342E"
  terracotta: "#D96B43"
  terracotta-ink: "#A94A26"
  stone: "#D2C9BD"
  stone-2: "#C4B9AB"
  ivory: "#F7F4EF"
  paper: "#FFFDF9"
  ink-soft: "#5A5249"
  ink-on-stone: "#4A433B"
  error: "#9A2A16"
typography:
  display:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "clamp(34px, 14.8cqi, 92px)"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "clamp(36px, 5vw, 64px)"
    fontWeight: 600
    lineHeight: 1.02
    letterSpacing: "-0.025em"
  voice:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "30px"
    fontWeight: 500
    lineHeight: 1.1
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Source Serif 4, Georgia, serif"
    fontSize: "26px"
    fontWeight: 600
    lineHeight: 1.1
    letterSpacing: "-0.015em"
  body:
    fontFamily: "Albert Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Albert Sans, Helvetica Neue, Arial, sans-serif"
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
    backgroundColor: "{colors.terracotta}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.r}"
    padding: "0 26px"
    height: "52px"
  button-dark:
    backgroundColor: "{colors.espresso}"
    textColor: "{colors.ivory}"
    rounded: "{rounded.r}"
    padding: "0 26px"
    height: "52px"
  price-card:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.espresso}"
    typography: "{typography.title}"
    padding: "22px"
  pick:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.r}"
    padding: "0 18px"
    height: "46px"
  input:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.espresso}"
    rounded: "{rounded.r}"
    padding: "12px 14px"
    height: "50px"
  ticket:
    backgroundColor: "{colors.ivory}"
    textColor: "{colors.espresso}"
    padding: "22px"
---

# Design System: ByRobbe

## Overview
**Creative North Star: "De marktkraam"**

The site is Robbe's stall at the Limburg weekly market, dressed in the ByRobbe brand. You buy from the person who made it, face to face: the striped awning overhead, the cards he wrote himself, the order you place at the counter. A real face, plain promises and one clear way to order are what a one-person studio needs to be trusted, and the stall says them all.

The brand comes from Robbe's own style guide and is binding: espresso, terracotta, stone and ivory, an editorial serif with a geometric sans, and his B/R mark. Espresso owns whole regions (hero, steps, footer) as the shade under the awning; ivory carries the reading sections between them; terracotta is the awning stripe and the action. The page rejects the agency template: no laptop mockups, no gradient heroes, no equal row of icon cards, no stock people.

**Key Characteristics:**
- Espresso fields under a terracotta and ivory striped valance with a scalloped edge.
- Cards in ivory, stone, terracotta and espresso stock, slightly tilted, taped or on a spike.
- Serif for headings, italic serif for Robbe's own voice, geometric sans for every fact.
- The stone order slip is the conversion and the page's close.
- One authored motion moment in the hero; everything else stands still.

## Colors
Robbe's four brand colours, used at page scale.

### Primary
- **Deep espresso charcoal** (#1E1B18): hero, steps band, nav, footer (a step deeper, #151310), dark cards, all body text on light grounds.
- **Warm terracotta amber** (#D96B43): primary buttons (with espresso text), valance stripes, the hero's key word and underline, terracotta cards, focus and selection. On ivory, text in terracotta uses the darker #A94A26.

### Neutral
- **Warm ivory** (#F7F4EF): page ground for reading sections, valance stripes, tickets, pick chips. Inputs and white cards use #FFFDF9.
- **Soft warm stone** (#D2C9BD): stone cards, the order slip, soft text on espresso. Secondary text on stone uses #4A433B; on ivory #5A5249.

### Named Rules
**The Shade Rule.** Espresso is a field, not an accent: it fills whole sections edge to edge.
**The One Accent Rule.** Terracotta is the only colour that calls for action; text in terracotta on ivory is always the darker #A94A26.

## Typography
**Serif:** Source Serif 4 (self-hosted variable, roman and italic). Editorial and calm, carries headings and Robbe's voice.
**Sans:** Albert Sans (self-hosted variable). Geometric, carries the wordmark, body, labels and controls.

### Hierarchy
- **Display** (serif 600, 14.8% of its column, 34–92px, line-height 1, -0.025em): the hero headline only. It scales with its own column so the longest word always fits; the key word is italic 500 in terracotta.
- **Headline** (serif 600, clamp 36–64px, line-height 1.02): section headings; the second half may switch to italic in terracotta.
- **Voice** (serif italic 500, 24–34px): "Wat mag het zijn?", "Liever direct?", the price card title, photo caption, signature.
- **Title** (serif 600, 24–38px): card and ticket titles.
- **Body** (sans 400, 17px, line-height 1.6, measure about 34em).
- **Label** (sans 700, 11.5–13px, +0.08–0.1em, uppercase): ticket tags and the slip's small print only.

## Layout
Container of 1180px max (`min(1180px, 100% - 40px)`, 32px gutter on phones). Sections on a 136px rhythm (96px on phones). Hero is a two-column grid (1.15fr / .85fr) that stacks below 860px; "Wat je krijgt" is a sticky heading column beside a six-column card table; steps are four tickets in a row, two below 1020px, one below 640px; contact is aside plus slip. Breakpoints: 1020px, 860px, 640px, 380px.

## Elevation & Depth
Objects on the stall have real, soft shadows; the page itself is flat.

**Shadow Vocabulary**
- Card: `0 1px 1px rgba(0,0,0,.15), 0 14px 24px -14px rgba(0,0,0,.55)`.
- Photo: `0 2px 3px rgba(0,0,0,.2), 0 24px 40px -18px rgba(0,0,0,.6)`.
- Button: `0 2px 0 rgba(0,0,0,.25), 0 10px 22px -12px rgba(0,0,0,.55)`, lifting on hover.
- Slip: `0 1px 2px rgba(0,0,0,.18), 0 30px 50px -30px rgba(0,0,0,.55)`.

## Shapes
Almost square: 2–3px corners. Shapes come from the market: scalloped valance (44px per stripe), tickets with punched half-holes and a dashed tear line, a serrated torn top edge on the slip, tape strips on cards, a wire spike under the hero card. Cards tilt between -1.4° and 1.8°.

## Components
- **Logo:** Robbe's B/R mark (`assets/byrobbe-mark.svg`; inline, the outline takes the text colour and the L and bowl stay terracotta) beside "ByRobbe" in Albert Sans 700. Also the favicon.
- **Valance:** terracotta and ivory stripes, each ending in a half-circle scallop. Hangs under the nav and opens the steps band.
- **Price card:** one promise per card, serif title, sans text; stock in paper, stone, terracotta or espresso.
- **Pick chips (hero):** ivory buttons that tick the matching option in the slip and jump to it; hover turns them stone with a slight tilt.
- **Ticket:** ivory, big serif numeral in #A94A26, small uppercase tag, dashed tear line, punched sides.
- **Buttons:** terracotta with espresso text and border (primary), espresso with ivory text (submit). Hover lifts 2px; active presses 1px; disabled is 60% opacity.
- **Inputs and chips on the slip:** paper with 2px espresso border; focus is a terracotta ring outlined in espresso; errors show a dark red border plus a message that names the fix. Checked chips turn terracotta with an espresso tick box.

## Do's and Don'ts
### Do:
- **Do** brand the site as ByRobbe only, with Robbe's mark.
- **Do** let espresso fill whole sections and keep text on it in #F7F4EF or #D2C9BD.
- **Do** keep real material only: Robbe's photo, real contact details, labelled concepts once example work returns.
- **Do** keep motion to the hero moment (underline drawing, card dropping onto its spike) with ease-out curves, no bounce, and respect reduced motion.
### Don't:
- **Don't** write "Rooijakkers Digital" anywhere.
- **Don't** add colours outside the four brand colours and their listed shades.
- **Don't** add eyebrows or kicker labels above headings.
- **Don't** add stock photos, invented reviews, client logos or numbers that are not true.
