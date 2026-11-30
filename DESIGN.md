---
name: Behow
description: A composed teaching-film landing world for an e-learning studio, with a quiet warm-neutral ground, near-black ink, one deep-teal field and numbered 16:9 frames between sprocket rows.
colors:
  ink: "#161b26"
  ink-hover: "#2a3142"
  ink-soft: "#535a68"
  ink-faint: "#666c7a"
  teal: "#1e5b57"
  ochre: "#c4973a"
  ochre-tint: "#f3ead8"
  ochre-ink: "#6b4f14"
  ground: "#f6f5f3"
  ground-tint: "#efeeea"
  panel: "#ffffff"
  leader: "#eceae6"
  line: "rgba(22, 27, 38, .12)"
  line-strong: "rgba(22, 27, 38, .22)"
typography:
  display:
    fontFamily: "Geist, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2.75rem, 6.4vw, 5rem)"
    fontWeight: 500
    lineHeight: 1.02
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Geist, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(2rem, 3.8vw, 3.1rem)"
    fontWeight: 500
    lineHeight: 1.05
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Geist, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.375rem"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "-0.02em"
  title-sm:
    fontFamily: "Geist, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.125rem"
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: "-0.01em"
  lead:
    fontFamily: "Geist, Helvetica Neue, Arial, sans-serif"
    fontSize: "clamp(1.125rem, 1.6vw, 1.25rem)"
    fontWeight: 400
    lineHeight: 1.55
  body:
    fontFamily: "Geist, Helvetica Neue, Arial, sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.6
  button:
    fontFamily: "Geist, Helvetica Neue, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "-0.005em"
  label:
    fontFamily: "Geist Mono, ui-monospace, SF Mono, Menlo, monospace"
    fontSize: "0.75rem"
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: "0.05em"
  frame-number:
    fontFamily: "Geist Mono, ui-monospace, SF Mono, Menlo, monospace"
    fontSize: "0.8125rem"
    fontWeight: 500
    lineHeight: 1
    letterSpacing: "0.06em"
  wordmark:
    fontFamily: "Spectral SC, Iowan Old Style, Georgia, serif"
    fontSize: "1.6rem"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "0.03em"
  end-title:
    fontFamily: "Spectral SC, Iowan Old Style, Georgia, serif"
    fontSize: "clamp(3.4rem, 8vw, 5.75rem)"
    fontWeight: 600
    lineHeight: 1
    letterSpacing: "0.02em"
rounded:
  chip: "6px"
  sm: "8px"
  md: "12px"
  full: "50%"
spacing:
  gutter: "24px"
  strip-gap: "clamp(16px, 2vw, 24px)"
  cta-gap: "12px"
  sprocket-band: "18px"
  section: "clamp(80px, 10vw, 128px)"
  nav-height: "68px"
components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.panel}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "0 20px"
    height: "46px"
  button-primary-hover:
    backgroundColor: "{colors.ink-hover}"
    textColor: "{colors.panel}"
  button-quiet:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.sm}"
    padding: "0 20px"
    height: "46px"
  button-quiet-hover:
    backgroundColor: "{colors.panel}"
    textColor: "{colors.ink}"
  button-small:
    padding: "0 16px"
    height: "40px"
  button-large:
    padding: "0 26px"
    height: "52px"
  result-chip:
    backgroundColor: "{colors.ochre-tint}"
    textColor: "{colors.ochre-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.chip}"
    padding: "7px 10px"
  panel-list:
    backgroundColor: "{colors.panel}"
    rounded: "{rounded.md}"
    padding: "0 clamp(20px, 3vw, 36px)"
  frame-screen:
    rounded: "{rounded.md}"
  end-card:
    backgroundColor: "{colors.panel}"
    rounded: "{rounded.md}"
    padding: "clamp(32px, 5vw, 64px)"
  nav:
    textColor: "{colors.ink-soft}"
    height: "{spacing.nav-height}"
---

# Design System: Behow

<!-- impeccable:design-map -->
Name: Behow
Colors: primary: ink #161b26; secondary: teal #1e5b57; tertiary: ochre #c4973a; neutral: ink-soft #535a68; primary: ink-hover #2a3142; tertiary: ochre-tint #f3ead8; tertiary: ochre-ink #6b4f14 (+7 more in the sidecar)
Fonts: Geist (display, headline, title, title-sm, lead, body, button); Geist Mono (label, frame-number); Spectral SC (wordmark, end-title)
Spacing: gutter 24px, strip-gap clamp(16px, 2vw, 24px), cta-gap 12px, sprocket-band 18px, section clamp(80px, 10vw, 128px), nav-height 68px
Radius: chip 6px, sm 8px, md 12px, full 50%
North Star: "The Screening Room"
Rules:
- The One Field Rule. Teal is a field, not a highlight.
- The Ink Is The Action Rule. Every primary action is near-black ink on white text.
- The Sparing Ochre Rule. Ochre appears in the third frame and the result chip, nowhere else.
- The One Weight Rule. Headings are Geist 500, never bold.
- The Two Title Cards Rule. Spectral SC sets the wordmark and "The End" title (plus the footer wordmark and the name in the about heading).
- The Measurement Rule. Mono uppercase is for measurements and labels attached to content: numbers, timings, names, results.
- The Screens Only Rule. Shadows belong to 16:9 screens.
Elevation:
- Screen lift: 0 1px 2px rgba(22, 27, 38, .06), 0 12px 32px -16px rgba(22, 27, 38, .22)
- Feature screen: 0 30px 60px -32px rgba(5, 20, 20, .8)
- Play button: 0 10px 24px -10px rgba(0,0,0,.45)
- Title-card inset: inset 0 0 0 10px #fff, inset 0 0 0 11px
Don't:
- Don't introduce a playful or condensed display face, or set headings bold.
- Don't add a saturated action colour; ink is the action.
- Don't add a dark theme or neon accents.
- Don't extend Spectral SC beyond the wordmark and "The End" title; no cream-and-serif page.
- Don't place a mono uppercase label above a heading as an eyebrow.
- Don't spread ochre beyond the third frame and the result chip.
Do:
- Do make every primary action an ink (#161b26) button with an 8px radius; use the quiet outlined button for the one secondary action.
- Do keep headings in Geist 500 with negative tracking (-0.02 to -0.04em).
- Do carry the film through structure: 16:9 frames, sprocket rows, mono frame numbers and timings, the film leader for missing video.
- (+3 more)
Full: .impeccable/design-full.md (read a section when you need its detail)
