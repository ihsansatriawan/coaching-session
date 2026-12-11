---
name: Ngobrol karir bareng Ihsan
description: A light personal-portfolio page for 1on1 career chats; a real person says hello, the price is a coffee.
colors:
  ink: "#0e1525"
  slate-mute: "#475169"
  call-blue: "#2150d6"
  call-blue-deep: "#1a40ad"
  morning-sky: "#c4d8fb"
  sky-wash: "#e4edfd"
  paper: "#ffffff"
  hairline: "rgba(33,80,214,0.16)"
  grid-rule: "rgba(33,80,214,0.07)"
typography:
  display:
    fontFamily: "Poppins, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(56px, 6.4vw, 96px)"
    fontWeight: 300
    lineHeight: 0.92
    letterSpacing: "-0.035em"
  headline:
    fontFamily: "Poppins, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(38px, 4.6vw, 64px)"
    fontWeight: 300
    lineHeight: 1.02
    letterSpacing: "-0.03em"
  statement:
    fontFamily: "Poppins, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(24px, 2.4vw, 34px)"
    fontWeight: 800
    lineHeight: 1
    letterSpacing: "-0.02em"
  figure:
    fontFamily: "Poppins, ui-sans-serif, system-ui, sans-serif"
    fontSize: "clamp(44px, 5.4vw, 76px)"
    fontWeight: 300
    lineHeight: 1
    letterSpacing: "-0.03em"
    fontFeature: "tnum"
  title:
    fontFamily: "Poppins, ui-sans-serif, system-ui, sans-serif"
    fontSize: "20px"
    fontWeight: 500
    lineHeight: 1.25
    letterSpacing: "-0.01em"
  body:
    fontFamily: "Poppins, ui-sans-serif, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Poppins, ui-sans-serif, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 500
    lineHeight: 1.4
rounded:
  card: "16px"
  pill: "999px"
  round: "50%"
spacing:
  gutter: "clamp(20px, 4vw, 56px)"
  section: "clamp(88px, 11vw, 150px)"
  card-pad: "28px"
  grid-gap: "16px"
  container: "1280px"
components:
  button-primary:
    backgroundColor: "{colors.call-blue}"
    textColor: "{colors.paper}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "15px 24px"
  button-primary-hover:
    backgroundColor: "{colors.call-blue-deep}"
    textColor: "{colors.paper}"
  button-line:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "15px 24px"
  button-round:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.round}"
    size: "44px"
  button-round-next:
    backgroundColor: "{colors.call-blue}"
    textColor: "{colors.paper}"
    rounded: "{rounded.round}"
    size: "44px"
  card-topic:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "{spacing.card-pad}"
  card-topic-key:
    backgroundColor: "{colors.call-blue}"
    textColor: "{colors.paper}"
    rounded: "{rounded.card}"
    padding: "{spacing.card-pad}"
  card-review-hero:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "16px 18px 14px"
  band-sky:
    backgroundColor: "{colors.sky-wash}"
    textColor: "{colors.ink}"
  panel-close:
    backgroundColor: "{colors.call-blue}"
    textColor: "{colors.paper}"
    rounded: "{rounded.card}"
    padding: "clamp(36px, 5vw, 64px)"
---

# Design System: Ngobrol karir bareng Ihsan

## Overview

**Creative North Star: "The Morning Coffee Chat"**

The page reads like a friend's portfolio opened over coffee in the morning: a white page that warms into a soft sky blue, a real person standing in the middle of the first screen, and a name said out loud in a relaxed italic. Nothing is staged as a sales funnel. The proof is people (photos, verbatim reviews, a career path) and the ask is small: a coffee.

Density is calm. Big quiet type and real photographs carry the weight; small text stays short and casual Indonesian, with English tech terms and the occasional inline emoji as tone of voice. One blue does every job that asks something of the visitor. The world follows the user's chosen reference: a light personal-portfolio layout with a big name, a half-body cutout over a sky gradient with a faint drafting grid, rounded photo frames, a stats row and a testimonial block.

**Key Characteristics:**
- White to sky-blue grounds only; one call blue for actions and "now".
- Two type voices from one family: Poppins italic 300 speaks, Poppins 800 uppercase declares.
- Real photographs and cutouts derived from them; no illustration.
- Hairline blue borders, pills for actions, 16px rounded frames.
- Things that move on their own show a timer and stop when touched, hovered, focused or off screen.

## Colors

A cool, light palette: ink and slate on white and sky, with one saturated blue.

### Primary
- **Call Blue** (#2150d6): every action (buttons, the "baca ceritanya" link, the active review ring, the "next" arrow, links in the price card), the "Sekarang" marker in the career path, the one highlighted topic card, and the closing panel. Also the star in the rating line, the ring on the quoted face in the first screen, the text-selection colour, caret and focus ring.
- **Call Blue Deep** (#1a40ad): hover and pressed state of Call Blue buttons only.

### Neutral
- **Ink** (#0e1525): all headings and body text on light grounds.
- **Slate Mute** (#475169): secondary text, captions, counters, struck old price. 6.5:1 or better on every light ground here.
- **Paper** (#ffffff): the page.
- **Sky Wash** (#e4edfd): full-width bands (reviews + stats, career path) and the price half of the price card.
- **Morning Sky** (#c4d8fb): the bottom of the first-screen gradient only.
- **Hairline** (rgba(33,80,214,0.16)): card borders, dividers, outline buttons.
- **Grid Rule** (rgba(33,80,214,0.07)): the 72px drafting grid behind the first screen, faded out by a mask. The faint ghost words ("SINI CERITA") use the same blue at 6.5%.

### Named Rules
**The One Blue Rule.** Call Blue means "this is for you to do" or "this is now". It is never used for decoration at full strength; decorative blue (grid, ghost word) stays at 7% or less.

**The Light Ground Rule.** Grounds are Paper, Sky Wash, Morning Sky (first screen only) or Call Blue (closing panel). No dark bands: the chosen reference is a light portfolio.

## Typography

**Display Font:** Poppins (self-hosted woff2, with ui-sans-serif, system-ui fallback)
**Body Font:** Poppins

**Character:** One geometric family with two voices: a thin italic that sounds like someone talking, and a heavy uppercase that states what this is.

### Hierarchy
- **Display** (italic 300, clamp(56px, 6.4vw, 96px), 0.92): the hello in the first screen ("HALO, INI IHSAN"). One per page.
- **Statement** (800 uppercase, 1.0): the role line ("TEMAN NGOBROL KARIR"). One per page, always one line directly under the name: clamp(24px, 2.4vw, 34px) from 900px up, clamp(20px, 6.4vw, 40px) below it. Under the line on phones sits one Slate Mute sentence of credentials (15px, "ex-Tokopedia & TikTok Shop"). The same voice also sets the 6.5% ghost word ("SINI CERITA", up to 236px), which is desktop only: below 900px it would be cut by the screen edge, so it is hidden.
- **Headline** (italic 300, clamp(38px, 4.6vw, 64px), 1.02, balanced): section headings. Long sentence headings drop to clamp(30px, 3.3vw, 46px) and may set their second sentence in Slate Mute.
- **Figure** (italic 300, clamp(44px, 5.4vw, 76px), tabular numerals): stats and years in the career path. The price uses 500 weight at clamp(52px, 6vw, 80px); the smaller price lockup beside the buttons uses 500 at clamp(28px, 2.6vw, 34px). The three facts in the first screen use the same voice smaller: 26px on phones, clamp(36px, 3.8vw, 52px) on desktop, each with a 13 to 14px Slate Mute label.
- **Title** (500, 19 to 22px, 1.25): card titles, company names, step titles.
- **Body** (400, 17px, 1.55, max 52ch): paragraphs. Review quotes run larger, clamp(20px, 2.05vw, 27px) at 1.45.
- **Label** (500, 13 to 15px): buttons, counters ("1 / 10", tabular), step labels in Call Blue.

### Named Rules
**The Two Voices Rule.** Italic 300 speaks (names, headings, numbers); 800 uppercase declares (one role line). Never set both in one line, and never use 800 for a section heading.

**The Inline Emoji Rule.** Emoji appear only at the end of a casual sentence, at most one per card or paragraph and a handful per page, glued to the last word with a no-break space and hidden from screen readers. Never as icons, in headings of the first screen, on buttons, in numbers or in review quotes (quotes keep the reviewer's own).

## Layout

A 1280px container with fluid gutters (clamp(20px, 4vw, 56px)) and section padding of clamp(88px, 11vw, 150px). Section heads are a two-column row: heading left, one muted sentence right-aligned to the heading's baseline.

The first screen is static (nothing in it animates) and shows evidence before the ask: who, what other people say, then the button. It is a two-column grid over an absolutely placed cutout.
- **900px and up:** the left column holds the name (two lines), the role line directly under it, a row of five overlapping reviewer faces with the rating and a "baca ceritanya" link, the price lockup (struck "Rp100.000" over "Rp50.000") with the action button "Ajak ngobrol" beside it, and one 14px line under them ("Diskon 50% · 45 menit · online lewat video call", the discount in Ink 500, the rest Slate Mute), and at the bottom the lede with the LinkedIn link. The one-line bio under the LinkedIn link is dropped on screens 900px tall or shorter so the first screen still fits. The right column holds the three facts stacked with Hairline rules (years, engineers led, mentor rank) and, at the bottom, the hero review card. The photo is centred at the bottom edge, sized clamp(420px, min(100svh - 170px, 52vw), 720px). The lede and the rating line stop before the photo's left edge, so text never sits on the cutout. The ghost word stays behind the photo.
- **Below 900px:** one column built so the action button ends inside the first phone screen (bottom edge at or above 670px at 375px wide): name, the role line, one line of credentials, then the photo aligned right with the review card laid over its lower-left corner (the card sits below the chin and never covers the face). Under the photo is a white floor the cutout stands on, holding the three facts in equal columns divided by Hairline rules, the faces and rating row, the price lockup and button on one row, and the discount and session format line under it. The middle fact column is slightly wider (1.12fr) so its 13px label stays on two lines. The lede and the LinkedIn link come after, on the same white (two columns from 701px). Between 600px and 900px the floor puts the button on the same row as the faces and rating, and sizes grow. The ghost word is hidden.
- **"baca ceritanya":** a real link to the reviews section. It also selects the quoted review (Johan Sutrisno's) in the carousel, so the visitor lands on the quote they just saw.

Grids: topics 3 columns (2 under 900px, 1 under 700px); career path 5 columns on a subgrid so years, dots, names, roles and topics align (3 columns under 1100px, a vertical line under 700px); stats 4 columns (2 under 900px); steps 3 columns (stacked under 900px).

## Elevation & Depth

Mostly flat, with tonal bands doing the layering. Shadows only lift things you press.

### Shadow Vocabulary
- **Button lift** (`box-shadow: 0 6px 16px -6px rgba(33,80,214,.55)`): Call Blue buttons at rest; `0 10px 22px -8px rgba(33,80,214,.65)` on hover with a 1px rise.
- **Key card glow** (`box-shadow: 0 18px 40px -24px rgba(33,80,214,.8)`): the single highlighted topic card, whose border matches its fill.
- **Overlay control** (`box-shadow: 0 6px 16px -8px rgba(14,21,37,.45)`): round buttons placed over photographs.

### Named Rules
**The Single Elevation Rule.** A surface declares one elevation: a hairline border or a shadow, never both. The hero review card takes the hairline: it is a quiet card, not something to press, and its white fill already separates it from the photo and the sky.

## Shapes

Gently rounded frames (16px) for cards, photo albums, the price card and the closing panel; full pills (999px) for text buttons and the follow link; perfect circles for icon buttons (44px) and reviewer faces (52px in the reviews, 32 to 40px in the first screen). Cutout photographs keep their real silhouette and sit on an edge (the first-screen bottom, the closing panel's bottom) so the cut never floats.

## Components

### Buttons
- **Shape:** full pill (999px); icon buttons are 44px circles.
- **Primary:** Call Blue fill, Paper text, 500 at 15px, padding 15px 24px, trailing arrow icon that slides 3px right on hover.
- **Hover / Focus:** Call Blue Deep fill, deeper lift, 1px rise; focus is a 2px Call Blue outline offset 3px.
- **Line:** Paper fill, Ink text, Hairline border, leading icon in Call Blue; border turns Call Blue on hover.
- **On Call Blue:** inverted (Paper fill, Call Blue text, Sky Wash on hover, white focus outline).
- **Unavailable:** Slate Mute fill, no shadow, not clickable, with a short note under it.
- **Labels follow the destination:** buttons before the price section say "Ajak ngobrol" and scroll to it; from the price section on they say "Daftar obrol" and open the booking link (a Google Form). The price is not in the label: it sits in the price lockup next to the button. The closing button carries `data-booking` and takes the price button's link once it is set; until then it scrolls to the price section.

### Calls between sections
- **Phone bottom bar (under 900px):** fixed to the bottom, Paper with a Hairline top border and no shadow, holding the struck normal price, the current price and "45 menit · online" stacked, and an "Ajak ngobrol" button to the price section. It slides in once the first-screen button has scrolled away and hides while the price section or the closing panel is on screen, since both have their own button. Respects the bottom safe area.
- **Desktop mid-page call (900px and up):** after the four stats in "Kata mereka", a Paper card on the Sky Wash band with one sentence, the price lockup and the "Ajak ngobrol" button. No border or shadow on the card; only the button lifts. Hidden on phones, where the bottom bar does this job.

### Price lockup (struck price)
The normal price is small and struck, the current price big under it: "Rp100.000" over "Rp50.000". Used beside the primary button in the first screen, the mid-page call and the closing panel (on Call Blue the struck price is Paper at 80%, 4.8:1, and the current price is Paper); the bottom bar carries a smaller stacked version. Struck price is Slate Mute, 14px, 400, a 1.5px line-through, tabular numerals; current price is Ink 500, tabular. Markup is `s` for the old price and `b` for the new, each preceded by screen-reader-only text ("Harga normal", ", sekarang"), because strikethrough alone is not announced.

**The Real Discount Rule.** The struck price is shown only because Rp100.000 is the real normal price and Rp50.000 the real current one (see PRODUCT.md). No countdown, no "slots left", no red, and no badge: "Diskon 50%" is plain Ink text in the line under the button. If the discount ends, remove the struck price everywhere (the lockup, the bottom bar and the price card) in one change.

### Share image (link preview)
`assets/og-image.png`, 1200×630, built from `assets/og-image-source.html` (open it at 1200×630 and screenshot). It is what Threads and other apps show when the link is shared, so it is the first screen for people who have not opened the page. It holds one verbatim review quote about talking to a friend (cut with "…"), the reviewer's face and name with the Call Blue ring, "Ngobrol karir bareng Ihsan" in the 800 voice, and the half-body cutout bleeding off the right edge. No price, rating card or credential list. Feeds crop it to about 2:1 and show it about 360px wide, so keep everything inside the middle 600px of height and nothing that matters under 40px. If the quote changes, update the image, `og:image:alt` and this note together.

### Cards / Containers
- **Corner Style:** 16px.
- **Background:** Paper with a Hairline border; the one key card is Call Blue with Paper text.
- **Internal Padding:** 28px; title on top, the supporting line pinned to the bottom.
- **Hero review card:** Paper with a Hairline border and no shadow, 16px radius, 16px 18px padding (10 to 12px on phones). A verbatim quote from a real ADPList review (cut with "…"), then the reviewer's face (32 to 36px) with a Call Blue ring, the name and the role. This reuses the reviews motif: the ring is the one that marks the active reviewer in "Kata mereka", and here it means "this is the face being quoted". The same face leads the stack of five reviewer faces beside the rating, with the same ring. Static in the first screen (no timer). Markup is figure, blockquote, figcaption; the face has empty alt because the name is in the text.

### Navigation
- Italic 300 name on the left, five 15px links with an underline that draws in from the left on hover, a small Call Blue pill on the right. Under 900px only the name and the pill remain; the pill is at least 44px tall and stays inside the gutter down to 320px.

### Timed carousels (signature)
The photo album and the reviews advance by themselves. The time left is always visible: a white bar across the top of the album (4.5s) and a Call Blue ring around the active reviewer's face (7 to 14s, by quote length). Both pause on mouse hover, touch, keyboard focus, a hidden tab or when less than 35% is on screen, and the pause button stops them for good. Reduced-motion users start paused. Controls: a tabular counter, pause/play, previous, and a Call Blue next.

### Career path (signature)
A horizontal line of hollow Ink dots under italic years, ending in a filled Call Blue "Sekarang" dot with a soft ring and a dashed line fading out to show the path continues.

## Do's and Don'ts

### Do:
- **Do** use Call Blue (#2150d6) for every action and for "now", and nothing else at full strength.
- **Do** say names, headings and numbers in Poppins italic 300 with tracking between -0.03em and -0.035em.
- **Do** use real photographs and cutouts made from them; place cutouts on an edge.
- **Do** give anything that moves on its own a visible timer and a pause control.
- **Do** keep tabular numerals on counters, stats, years and prices.

### Don't:
- **Don't** add dark section bands; grounds stay white, sky or Call Blue.
- **Don't** combine a hairline border and a soft shadow on one surface.
- **Don't** use emoji as icons, on buttons, in numbers or more than once per card or paragraph.
- **Don't** add labels above headings; the heading carries the section.
- **Don't** extend the drafting grid beyond the first screen; it belongs to the reference's hero only.
