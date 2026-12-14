---
name: ByRobbe
description: Websites voor lokale zaken in Limburg, getekend als een bouwplan door wie ze ook bouwt.
colors:
  ink: "#1E1B18"
  ink-2: "#4A433B"
  ink-3: "#4A433B"
  ink-line: "#4A433B"
  paper: "#F7F4EF"
  paper-2: "#FFFDF9"
  stone: "#D2C9BD"
  accent: "#D96B43"
  accent-ink: "#A94A26"
  error: "#9A2A16"
typography:
  display:
    fontFamily: "Source Serif 4, Georgia, Times New Roman, serif"
    fontSize: "clamp(40px, 13.4cqi, 96px)"
    fontWeight: 600
    lineHeight: 0.98
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "Source Serif 4, Georgia, Times New Roman, serif"
    fontSize: "clamp(36px, 5vw, 64px)"
    fontWeight: 600
    lineHeight: 1.04
    letterSpacing: "-0.02em"
  quote:
    fontFamily: "Source Serif 4, Georgia, Times New Roman, serif"
    fontSize: "clamp(30px, 3.8vw, 50px)"
    fontWeight: 500
    lineHeight: 1.15
    letterSpacing: "-0.015em"
  title-large:
    fontFamily: "Source Serif 4, Georgia, Times New Roman, serif"
    fontSize: "clamp(24px, 2.4vw, 32px)"
    fontWeight: 600
    lineHeight: 1.1
  title:
    fontFamily: "Source Serif 4, Georgia, Times New Roman, serif"
    fontSize: "clamp(21px, 2vw, 26px)"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "-0.01em"
  voice:
    fontFamily: "Source Serif 4, Georgia, Times New Roman, serif"
    fontSize: "24px"
    fontWeight: 500
    lineHeight: 1.15
  body:
    fontFamily: "Albert Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.6
  button:
    fontFamily: "Albert Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 700
    lineHeight: 1
  label:
    fontFamily: "Albert Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "0.08em"
  ref:
    fontFamily: "Albert Sans, Helvetica Neue, Arial, sans-serif"
    fontSize: "11px"
    fontWeight: 600
    lineHeight: "24px"
    letterSpacing: "0.1em"
rounded:
  r: "2px"
  full: "50%"
spacing:
  s1: "8px"
  s2: "16px"
  s3: "24px"
  s4: "32px"
  s5: "48px"
  s6: "72px"
  s7: "112px"
  pad: "clamp(20px, 4vw, 56px)"
  sheet: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.r}"
    padding: "0 22px"
    height: "52px"
  button-primary-hover:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
  button-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    typography: "{typography.button}"
    rounded: "{rounded.r}"
    padding: "0 22px"
    height: "52px"
  button-ink-hover:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.ink}"
  button-small:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r}"
    padding: "0 16px"
    height: "40px"
  lang-toggle:
    textColor: "{colors.ink}"
    rounded: "{rounded.r}"
    width: "44px"
    height: "40px"
  title-cell:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    padding: "22px 20px 20px"
  title-cell-project:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    padding: "22px 20px 20px"
  title-cell-designer:
    backgroundColor: "{colors.stone}"
    textColor: "{colors.ink}"
    padding: "22px 20px 20px"
  pick:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.r}"
    padding: "8px 14px"
    height: "44px"
  pick-hover:
    backgroundColor: "{colors.paper-2}"
  spec-row:
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    padding: "22px 0 24px"
  phase-numeral:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    rounded: "{rounded.full}"
    size: "56px"
  phase-numeral-first:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    size: "56px"
  phase-tag:
    textColor: "{colors.accent}"
    padding: "3px 10px"
  slip-head:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.paper}"
    padding: "18px 24px"
  slip-field:
    textColor: "{colors.ink}"
    padding: "14px 24px 16px"
  slip-field-focus:
    backgroundColor: "{colors.paper-2}"
---

# Design System: ByRobbe

## Overview
**Creative North Star: "Het bouwplan"**

The site is one drawing sheet for the visitor's future website, drawn and annotated by the person who will also build it. Ivory paper sits inside a thin espresso frame; the edges carry grid references (A to D across the top of the hero, 1 to 5 down the left edge, one per section); the facts live in a title block and a numbered specification, the process is drawn as a blueprint, and the request form is the order sheet you sign. Trust comes from the drawing itself: precise, ruled, signed with a real name and a real face.

The brand comes from Robbe's own style guide and is binding: espresso, terracotta, stone and ivory, an editorial serif with a geometric sans, and his B/R mark. Espresso is the ink of every line and the one blueprint field; ivory is the paper; stone is tracing paper, filled title-block cells and construction lines; terracotta is the red pencil, reserved for the key word, revision marks and the action. The sheet rejects the agency landing page (laptop mockups, gradient heroes, an equal row of icon cards, stock people) and the costume of any other trade: nothing is tilted, taped or shadowed.

**Key Characteristics:**
- One framed sheet, 1280px wide, with espresso hairlines dividing every row and grid references on its edges.
- Two inks on the linework: espresso hairlines, terracotta pencil; stone only for soft construction lines.
- A title block (titelhoek) under the hero, four columns that line up with the A to D references.
- Ruled, numbered rows for the specification (bestek) and labelled cells for the order sheet.
- One espresso blueprint field with a faint 96px grid for the process.
- Motion from the taste-skill layer (assets/motion, assets/moments): the hero enters once on load (headline lines rise, the rest fades up), the portrait develops like a print (the dealt `picture-develops` moment, film look), the key-word underline and dimension lines draw in; buttons step and press, links draw their underline.

## Colors
Robbe's four brand colours, used as paper, ink, tracing paper and red pencil.

### Primary
- **Deep espresso charcoal** (#1E1B18): every hairline and frame, all body text on ivory, the blueprint field (process), the project cell of the title block, the order sheet header, the footer and the secondary button.
- **Warm terracotta amber** (#D96B43): the red pencil. Primary buttons (with espresso text), the hero underline stroke, the first phase numeral, phase tags and italic accents on espresso, checked boxes, focus rings and selection. As text on ivory it is always the darker #A94A26 (the key word, specification numerals, the signature, link hovers).

### Neutral
- **Warm ivory** (#F7F4EF): the paper of the whole sheet, nav included, and the text colour on espresso. Fields being filled in and hovered picks lift to #FFFDF9.
- **Soft warm stone** (#D2C9BD): tracing paper. Fills the designer cell and the "Wat mag het zijn?" cell of the title block, draws the soft construction lines (grid references, chip rules, contact rows), and is the secondary text on espresso.
- **Secondary inks**: #4A433B (7:1 or more) for secondary text and labels on ivory, #4A433B for secondary text on stone and for the grid lines of the blueprint field.
- **Error** (#9A2A16): field error borders and messages only.

### Named Rules
**The Red Pencil Rule.** Terracotta marks what the drawer wants you to notice or do: the key word, a revision, the action. It never fills a section and never draws structure.
**The Two Ink Rule.** Linework is espresso (1px hairlines) or, for soft construction lines, stone; on the blueprint field it turns to ivory, stone and #4A433B. No other colour draws a line.
**The One Blueprint Rule.** Espresso fills exactly one content field (the process) plus the footer; everything else is ivory paper.

## Typography
**Serif:** Source Serif 4 (self-hosted variable, roman and italic). Editorial and drawn; carries every heading, the quote and Robbe's voice in italic.
**Sans:** Albert Sans (self-hosted variable). Geometric and exact; carries the wordmark, body, buttons, every title-block field, grid reference and form label.

### Hierarchy
- **Display** (serif 600, 13.4% of its column, 40–96px, line-height 0.98, -0.03em): the hero headline only, the main drawn element of the sheet. It scales with its own column; the key word is italic 500 in #A94A26 with a hand-drawn terracotta underline.
- **Headline** (serif 600, clamp 36–64px, line-height 1.04, -0.02em, balanced): section headings. The second sentence switches to italic 500 in #A94A26 (terracotta on espresso).
- **Quote** (serif 500, clamp 30–50px, line-height 1.15): the about statement; its closing clause in italic #A94A26.
- **Title large** (serif 600, clamp 24–32px, line-height 1.1): phase titles on the blueprint.
- **Title** (serif 600, clamp 21–26px, line-height 1.2): specification items; also the 28px success heading.
- **Voice** (serif italic 500, 19–34px): "Wat mag het zijn?" (24px), the order sheet title (28px), "Liever direct?" (22px), the signature (34px).
- **Body** (sans 400, 17px, line-height 1.6, measure 34em in ledes); secondary paragraphs 15–16px.
- **Button** (sans 700, 16px; 14px on the small nav button).
- **Label** (sans 600, 12px, +0.08em, uppercase, #5A5249): title-block field names, dimension text, the caption's small print, the order sheet note. Form field labels on the sheet use the same voice at 11px.
- **Reference** (sans 600, 11px on a 24px line, +0.1em): the A–D and 1–5 grid references.

## Layout
One centred sheet of 1280px max (`--sheet`) with espresso hairlines on both sides, inset 8–20px from the viewport below 1320px. Inner padding is `clamp(20px, 4vw, 56px)`. Every section is a row closed by a 1px espresso rule; sections breathe `clamp(72px, 9vw, 128px)` top and bottom. Spacing sits on an 8px module (8, 16, 24, 32, 48, 72, 112).

The hero opens with a 24px band of column references A–D, then two equal columns divided by a hairline (headline left, portrait plate right), then the full-width title block on the same four columns. Each section gets a row reference (1–5) in a 24px box at its top-left corner. Body sections are two equal columns with a doubled gutter: a sticky heading beside the ruled specification, the quote beside the about text, a sticky aside beside the order sheet. Phases run four across on a shared horizontal hairline and become a vertical timeline below 860px.

Breakpoints: 1320px (sheet insets), 1020px (title block to three columns, project, designer and order cells full width), 860px (single column, nav links hidden, phases vertical), 640px (title block to one column, picks one per row), 560px (form fields one per row), 420px (compact nav).

## Elevation & Depth
Flat. A drawing has no shadows: depth comes only from hairlines, stone fills and the single espresso field. The blueprint grid (#4A433B lines every 96px at 50% opacity) fades out at the top and bottom of its field.

**Shadow Vocabulary**
- None for elevation. `box-shadow` is used only as a ring: `0 0 0 3px` terracotta on focused standalone inputs, `inset 0 0 0 2px` terracotta on a focused order-sheet cell, `inset 0 0 0 2px` error red on an invalid cell, and a fading terracotta ring (`0 0 0 6px rgba(217,107,67,.45)` to 0) when a hero pick fills the order sheet.

### Named Rules
**The Flat Sheet Rule.** Nothing lifts off the paper. If an element needs separation, give it a hairline or a stone fill, never a shadow.

## Shapes
Square drawing geometry. Controls (buttons, picks, chips, the language toggle) have a barely softened 2px corner; cells, rows, the portrait plate and the order sheet are square-cornered and outlined in 1px espresso. The only circles are the 56px phase numerals. Checkboxes are drawn as 12–14px outlined squares that fill terracotta. Dimension lines are 1px espresso with end ticks, labelled in small uppercase sans on a paper knockout. The hero underline is the one freehand stroke (3px terracotta, round caps).

## Components
- **Logo:** Robbe's B/R mark (inline SVG on the main page in the text colour; `assets/byrobbe-mark.svg` on privacy and 404) beside "ByRobbe" in Albert Sans 700, 21px. Also the favicon.
- **Navigation:** sticky ivory bar (72px; 64px below 420px) closed by a hairline; text links at 15px 500 that gain a 1px espresso underline on hover; an outlined 44×40 language toggle that fills espresso on hover; the small primary button "Plan een gesprek".
- **Buttons:** precise and inked. Primary: terracotta with espresso text and a 1px espresso border, 52px tall, trailing arrow; hover swaps to espresso with ivory text and nudges the arrow 3px right; active presses 1px; disabled is 60% opacity. Ink variant (submit): espresso with ivory text, hover to terracotta. On the blueprint, primary hovers to ivory.
- **Call link:** semibold text with a phone icon on a 1px espresso underline; hover turns both to #A94A26.
- **Grid references:** A–D in a 24px band across the hero, 1–5 as a 24px corner box on each section, stone rules, #5A5249 text (stone on the blueprint).
- **Portrait plate:** Robbe's photo at 4:5 in a 1px espresso frame, a width dimension line above and a height dimension line to the left with uppercase labels; no caption under the picture (taste-skill house rule). The designer sign-off (Ontwerp en bouw · Robbe Rooijakkers · Beschikbaar) sits at the foot of the hero copy column.
- **Title block (signature):** a four-column ruled grid. The project cell is espresso with a stone field name and a serif value; three specification cells carry a field number knocked into the top rule, a sans bold fact and a short line; the designer cell (stone) holds Robbe's name in serif and an availability line with a check; the order cell (stone, three columns wide) asks "Wat mag het zijn?" beside the picks.
- **Pick:** transparent button (the secondary button family, like the language toggle), in the stone "Wat mag het zijn?" block of the contact aside, with a 1px espresso border and an outlined square; hover lifts to #FFFDF9 and fills the square terracotta. Clicking ticks the matching option on the order sheet, scrolls there and flashes a terracotta ring.
- **Specification (bestek):** an ordered list between espresso rules; each row is a terracotta tabular numeral (#A94A26), a serif title and a secondary sans line in three columns (numeral and title over text below 560px).
- **Phases (blueprint):** 56px outlined circle numerals on a shared stone line, the first filled terracotta; serif title, stone text, and a terracotta outlined tag stating what the visitor receives.
- **Order sheet (aanvraagblad):** an outlined panel with an espresso header (italic serif title, uppercase small print). Each field is a ruled cell with an 11px uppercase label and a borderless input; side-by-side fields are split by a hairline. Focus fills the cell #FFFDF9 with an inset terracotta ring; an error draws an inset red ring plus a message that names the fix. Needs are a two-column ruled checklist; a checked item turns semibold with a terracotta square. The ink button sends.
- **Direct contact:** under an italic serif "Liever direct?", phone and email as full-width rows on stone rules, hover in #A94A26.
- **Footer:** espresso band, ivory mark and wordmark, stone text, links underlined in #4A433B that turn terracotta-underlined ivory on hover.
- **Privacy and 404:** the same sheet language at document scale: ivory ground, framed column with espresso side rules, sections opened by a hairline, a paper card with a 1px espresso border, the primary button on 404.

## Do's and Don'ts
### Do:
- **Do** brand the site as ByRobbe only, with Robbe's B/R mark beside the wordmark.
- **Do** draw structure with 1px espresso hairlines and keep every element on the sheet's columns; soft construction lines are stone.
- **Do** keep terracotta for the red pencil: the key word, revision marks, numerals, the action; as text on ivory always #A94A26.
- **Do** keep text on espresso in #F7F4EF or #D2C9BD.
- **Do** keep real material only: Robbe's photo, his name in the title block, real contact details, labelled concepts once example work returns.
- **Do** keep motion to the hero entrance, the one dealt moment (the portrait develops) and the drawing of the underline and dimension lines, all once, plus the kit's hover and press layer (never set a `.btn` transform or transition in page CSS), and show everything at once under reduced motion.
### Don't:
- **Don't** write "Rooijakkers Digital" anywhere.
- **Don't** add colours outside the four brand colours and their listed shades.
- **Don't** add eyebrows or kicker labels above section headings; uppercase labels belong only to title-block fields, dimension lines and form fields.
- **Don't** add drop shadows, tilts, tape or rounded cards; the sheet is flat and square.
- **Don't** add stock photos, invented reviews, client logos or numbers that are not true.
