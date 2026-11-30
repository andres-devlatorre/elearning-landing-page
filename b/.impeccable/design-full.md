---
name: Behow (variant B)
description: Courses people actually finish. A calm production desk where an expert's course moves visibly from brief to launch.
colors:
  ground: "#f1f4f2"
  panel: "#ffffff"
  ink: "#0f1d19"
  ink-hover: "#24352f"
  ink-soft: "#4a5a54"
  ink-faint: "#5d6b66"
  evergreen: "#135443"
  evergreen-tint: "#e2ece7"
  apricot: "#f2aa6b"
  apricot-hover: "#f5ba86"
  apricot-tint: "#fbeadb"
  apricot-ink: "#7a4515"
  screen: "#e4ebe7"
  line: "rgba(15, 29, 25, .10)"
  line-strong: "rgba(15, 29, 25, .18)"
  on-dark: "rgba(255, 255, 255, .82)"
typography:
  display:
    fontFamily: "Inter Tight, Inter, system-ui, sans-serif"
    fontSize: "clamp(2.75rem, 5.6vw, 5.25rem)"
    fontWeight: 500
    lineHeight: 1.02
    letterSpacing: "-0.025em"
  headline:
    fontFamily: "Inter Tight, Inter, system-ui, sans-serif"
    fontSize: "clamp(2.25rem, 4.4vw, 3.75rem)"
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: "-0.03em"
  headline-sm:
    fontFamily: "Inter Tight, Inter, system-ui, sans-serif"
    fontSize: "clamp(2rem, 3.6vw, 3rem)"
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: "-0.03em"
  step:
    fontFamily: "Inter Tight, Inter, system-ui, sans-serif"
    fontSize: "clamp(2.5rem, 4vw, 3.5rem)"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.035em"
  title:
    fontFamily: "Inter Tight, Inter, system-ui, sans-serif"
    fontSize: "1.25rem"
    fontWeight: 500
    lineHeight: 1.35
    letterSpacing: "-0.01em"
  lead:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "clamp(1.125rem, 1.6vw, 1.3125rem)"
    fontWeight: 400
    lineHeight: 1.45
  body:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.55
    fontFeature: "\"cv11\", \"ss01\""
  button:
    fontFamily: "Inter, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 500
    lineHeight: 1
  label:
    fontFamily: "IBM Plex Mono, ui-monospace, monospace"
    fontSize: "0.75rem"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "0.08em"
  wordmark:
    fontFamily: "Inter Tight, Inter, system-ui, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 650
    lineHeight: 1
    letterSpacing: "0.14em"
rounded:
  inner: "5px"
  btn: "6px"
  sm: "8px"
  inset-video: "10px"
  video: "12px"
  window: "14px"
  photo: "16px"
  card: "18px"
  panel: "28px"
  panel-phone: "20px"
  full: "50%"
spacing:
  gutter: "24px"
  chapter: "clamp(96px, 9vw, 136px)"
  beat: "clamp(20px, 2.5vw, 32px)"
  title-to-content: "56px"
  wrap: "1312px"
  nav-height: "72px"
components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
    typography: "{typography.button}"
    rounded: "{rounded.btn}"
    padding: "0 20px"
    height: "46px"
  button-primary-hover:
    backgroundColor: "{colors.ink-hover}"
  button-small:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
    rounded: "{rounded.btn}"
    padding: "0 16px"
    height: "40px"
  button-on-dark:
    backgroundColor: "{colors.apricot}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.btn}"
    padding: "0 20px"
    height: "46px"
  button-on-dark-hover:
    backgroundColor: "{colors.apricot-hover}"
  tab-selected:
    backgroundColor: "{colors.apricot}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "22px 22px 24px"
  card:
    backgroundColor: "{colors.panel}"
    rounded: "{rounded.card}"
    padding: "28px"
  panel:
    backgroundColor: "{colors.panel}"
    rounded: "{rounded.panel}"
  colour-field:
    backgroundColor: "{colors.evergreen}"
    textColor: "{colors.panel}"
    rounded: "{rounded.panel}"
  result-chip:
    backgroundColor: "{colors.apricot-tint}"
    textColor: "{colors.apricot-ink}"
    typography: "{typography.label}"
    rounded: "6px"
    padding: "5px 8px"
---

# Design System: Behow (variant B)

This is variant B of the Behow landing page (the `b` folder), an A/B experiment against variant A at the repo root. Variant A's system lives in the design notes at the repo root. The two share `PRODUCT.md` and nothing visual.

## Overview

**Creative North Star: "The Production Desk"**

Behow's course is shown being made. The page is a calm, organised studio desk: white work surfaces on a cool paper ground, a course player on screen, and a status card that moves from Brief to Launch. The visitor, usually an expert who has never made a course, should leave feeling the process is managed for them. Nothing on the desk is loud. The work carries the interest, not decoration.

The structure borrows the confidence of a serious software site: a centred hero, tabs over one large panel, a headline split into a grey and a black line, one inset colour field. Behow makes that structure its own through the course itself: the player mock, the Course status card and the film-leader stand-ins for missing video. It is light only, serious rather than playful, and restrained. Near-black is the action colour, evergreen is the one colour field, and apricot is the warm light that marks selection and success.

**Key Characteristics:**
- Cool paper ground (#f1f4f2) with white panels and hairline borders; shadows only on things that float.
- One headline family, Inter Tight at 500, with tight negative tracking; never bold.
- Near-black buttons on light surfaces, apricot buttons on evergreen.
- Evergreen for every dark surface: the top bar, the colour field and the closing call.
- Mono uppercase for measurements and labels attached to content: timings, results, placeholders, the call's length.
- One gap between all sections, owned by the page rather than by each section.
- One authored motion moment: the Course status card ticking through its stages.

## Colors

Cool, quiet neutrals, one deep green field and one warm accent.

### Primary
- **Production Ink** (#0f1d19): every primary action on light surfaces, all headings and body text. Hover lifts to **Ink Hover** (#24352f).

### Secondary
- **Evergreen** (#135443): every dark surface (announcement bar, the "See our work" colour field, the closing call panel), plus done-state dots, the progress fill, icon strokes and the focus ring on light surfaces. **Evergreen Tint** (#e2ece7) is the current-lesson highlight and progress track.

### Tertiary
- **Apricot** (#f2aa6b): the selected service tab, the button on evergreen, field icon strokes, list marks and the "in progress" dot. Hover is **Apricot Hover** (#f5ba86). **Apricot Tint** (#fbeadb) with **Apricot Ink** (#7a4515) makes the result chip; Apricot Tint is also the text selection colour.

### Neutral
- **Cool Paper** (#f1f4f2): the page ground and the sticky nav (at 92% with blur).
- **Panel White** (#ffffff): showcase, step cards, quote cards, FAQ list, about panel, the player window.
- **Soft Ink** (#4a5a54): secondary text, descriptions, captions.
- **Faint Ink** (#5d6b66): the grey first line of split headlines, timings, footer labels, placeholder client names.
- **Screen** (#e4ebe7): empty video and photo slots, the player screen.
- **Hairline** (rgba(15, 29, 25, .10)) and **Strong Hairline** (rgba(15, 29, 25, .18)): borders and dividers.
- **On Dark** (rgba(255, 255, 255, .82)): secondary text on evergreen.

### Named Rules
**The Ink Is The Action Rule.** On light surfaces every primary action is a Production Ink button with white text. On evergreen it becomes apricot with ink text. No other button colours.

**The One Green Rule.** Every dark surface uses the same Evergreen. A second, darker green reads as a mismatch, not a system.

**The Warm Light Rule.** Apricot marks selection, warmth and success: the chosen tab, the button on dark, list marks, the in-progress dot, the result chip. It is never a large field outside the selected tab.

## Typography

**Display Font:** Inter Tight (with Inter, system-ui)
**Body Font:** Inter (with system-ui), features cv11 and ss01
**Label/Mono Font:** IBM Plex Mono 500

**Character:** A tight, confident grotesk for headlines over a highly legible text face, with a mono kept for the measurable. It reads as competent and current, never quirky.

### Hierarchy
- **Display** (500, clamp(2.75rem, 5.6vw, 5.25rem), 1.02, -0.025em): the hero headline only.
- **Headline** (500, clamp(2.25rem, 4.4vw, 3.75rem), 1.05, -0.03em): section titles. The split form sets the first line in Faint Ink and the second in Production Ink.
- **Headline small** (500, clamp(2rem, 3.6vw, 3rem), 1.05, -0.03em): the FAQ intro, the closing call, the service panel title (up to 3rem at 3.4vw).
- **Step** (500, clamp(2.5rem, 4vw, 3.5rem), 1, -0.035em): the one-word step names Brief, Produce, Launch.
- **Title** (500, 1.25rem, 1.35): field points and quotes. Tab titles use 1.0625rem.
- **Lead** (400, clamp(1.125rem, 1.6vw, 1.3125rem), 1.45): the hero subline, max 40ch.
- **Body** (400, 1.0625rem, 1.55): running text, 44 to 52ch in panels.
- **Label** (IBM Plex Mono 500, 0.75rem, 0.08em, uppercase): announcement bar, step timings, result chips, video notes, footer headings, language switch, the call's length and price.
- **Wordmark** (Inter Tight 650, 1.125rem, 0.14em, uppercase): "BEHOW" in the nav and footer.

### Named Rules
**The One Weight Rule.** Headings are Inter Tight 500 with negative tracking (-0.01 to -0.035em). Never bold.

**The Split Headline Rule.** The grey-then-black headline is the page's signature title device. It appears at most twice on a page.

**The Measurement Rule.** Mono uppercase is for measurements and labels attached to content. It never sits above a heading as an eyebrow.

## Layout

A centred 1312px container with a 24px gutter on each side (`width: min(100% - 48px, 1312px)`).

- **Page rhythm:** `main` is a flex column whose `gap` is the only space between sections: `--chapter`, clamp(96px, 9vw, 136px), about 130px at 1440 and 96px on phones. Sections carry no vertical padding of their own. `main` also carries `--chapter` as bottom padding before the footer.
- **Joined sections:** sections that read as one move are pulled together to `--beat`, clamp(20px, 2.5vw, 32px). Currently: the founder panel into the closing call.
- **Inside a section:** title to content is 56px; field head to video 48px; video to points 64px.
- **Hero:** top padding clamp(72px, 9vw, 120px), centred, with client names in one row of four directly under the buttons.
- **Grids:** service tabs 4 columns, showcase 5fr / 7fr, steps and quotes 3 columns, FAQ 5fr / 7fr, about 1fr / 1.15fr, footer 2fr 1fr 1fr 1.3fr.
- **Anchors:** `scroll-padding-top: 120px`, so every heading lands about 48px under the 72px sticky nav.
- **Breakpoints:** 1080px (tabs 2×2, showcase stacks, menu collapses), 860px (steps, quotes and field points stack; announcement links hide), 720px (phone: the services area shows only the status card, quotes become a horizontal snap row at 86%, client names go 2×2, panels round to 20px, the booking dock appears).

## Elevation & Depth

Flat by default. Depth comes from white panels on the paper ground and hairline borders. Shadows appear only on things that float above the desk: the player window, the status card, the play button, the mobile booking dock and the feature video.

### Shadow Vocabulary
- **Lift** (`box-shadow: 0 1px 2px rgba(15, 29, 25, .06), 0 12px 32px -8px rgba(15, 29, 25, .16)`): the player window, the status card, the play button, the booking dock.
- **Feature screen** (`box-shadow: 0 24px 60px -20px rgba(0, 0, 0, .45)`): the trailer inside the colour field.

### Named Rules
**The Floating Things Rule.** Cards, panels and the colour field never carry shadows. Only windows, popovers and screens float.

## Shapes

Soft, consistent rounding that grows with the size of the surface: 5px the active segment inside the 8px language switch, 6px buttons, 8px small controls and the player screen, 10px videos inset in quote cards, 12px videos and the status card, 14px the player window, 16px the founder photo, 18px cards and tabs, 28px large panels (20px on phones). Borders are 1px hairlines. The list marks are a circle, a square and a triangle in apricot and evergreen, one per item.

## Components

### Buttons
Calm and assured.
- **Shape:** 6px radius, 46px tall (40px small, 50px block on phones).
- **Primary:** Production Ink background, white Inter 500 at 1rem, 0 20px padding.
- **On dark:** Apricot background with ink text, used on evergreen only.
- **Hover / Focus:** background shifts to Ink Hover or Apricot Hover over 0.2s. Focus is a 2px Evergreen outline with 3px offset. On evergreen surfaces the outline should switch to white; this is not yet implemented (see the audit of 2026-11-26).
- **Text link:** Inter 500 with a 1px underline at 5px offset in Strong Hairline, darkening to the text colour on hover. A light version sits on evergreen.

### Service tabs
- Four tabs over one showcase panel. Each is an icon (26px, 1.6 stroke, evergreen), a title and a short line.
- **Selected:** the whole tab fills apricot, the icon turns ink. Hover on unselected tabs is a 4.5% ink tint.
- Arrow keys, Home and End move between tabs. The panel fades in (0.45s, 6px rise) only when the visitor switches tabs.

### Cards / Containers
- **Step and quote cards:** Panel White, 18px radius, Hairline border, 28px padding, no shadow.
- **Showcase, about panel:** Panel White, 28px radius, Hairline border.
- **Colour field and closing call:** Evergreen, 28px radius, white text, On Dark for secondary text.

### Navigation
- A 42px Evergreen announcement bar in mono uppercase above a 72px sticky nav on Cool Paper at 92% with a 10px blur and a hairline bottom border.
- Links in Inter 500 at 86% opacity, full on hover; the EN/ES switch is a bordered segmented control with the active language in ink; a small ink "Book a call" on the right.
- Below 1080px the links collapse into a full-width dropdown behind a three-line toggle; below 720px the nav button hides and the booking dock takes over.

### Course status card (signature)
The page's one authored motion moment and its most Behow-specific element.
- A white card (12px radius, Lift shadow) titled "Course status" with a progress meter and five rows: Brief, Scripts, Filming, Build, Launch.
- Done rows show an evergreen dot, the in-progress row an apricot dot, the next row plain text.
- The first time it is 60% in view, rows reveal one by one every 520ms while the meter fills, stopping at "Build: In progress"; that dot then pulses three times. Without JavaScript, or with reduced motion, it shows the final state.

### Course player mock
A browser-style window (14px top radius, Lift shadow) with a lesson list (done, current, upcoming) and a 16:9 screen with a film-leader frame numbered "2" and a progress bar. Decorative and hidden from assistive technology. Hidden on phones.

### Video stand-ins
Missing videos render as a film leader on Screen: crosshairs, two rings and a frame number, with a mono "coming soon" note. Real videos load YouTube only when the white 72px play button is clicked.

### Result chip
Apricot Tint with Apricot Ink, mono uppercase at 0.6875rem, 6px radius, 5px 8px padding. Above each client quote.

### Founder host line
In the closing call: a 48px circular portrait (an outline figure until the photo exists), "With [Name], founder" in white, and the call's length and price in mono On Dark.

### Mobile booking dock
A full-width ink "Book a call" pinned 12px from the bottom on phones. It slides in once the hero buttons scroll away and steps aside while the closing call is on screen.

## Do's and Don'ts

### Do:
- **Do** make every primary action a Production Ink (#0f1d19) button with a 6px radius on light surfaces, and an Apricot (#f2aa6b) button on Evergreen.
- **Do** use Evergreen (#135443) for every dark surface.
- **Do** keep headings in Inter Tight 500 with negative tracking (-0.01 to -0.035em).
- **Do** space sections only with `--chapter` on `main`, and join paired sections with `--beat`.
- **Do** keep panels white on Cool Paper with 1px hairlines, and reserve shadows for floating windows and screens.
- **Do** use mono uppercase for timings, results, placeholders and other measurements.
- **Do** keep unconfirmed facts in brackets until the real value is supplied.

### Don't:
- **Don't** add a dark theme, neon accents or a second green.
- **Don't** introduce a playful or quirky display face, or set headings bold.
- **Don't** put a mono label above a heading as an eyebrow.
- **Don't** add vertical padding to individual sections; it stacks into uneven gaps.
- **Don't** use the split grey-and-black headline more than twice on a page.
- **Don't** spread apricot into large fields beyond the selected tab.
- **Don't** add a second scroll-triggered animation; the status card is the one moment.
