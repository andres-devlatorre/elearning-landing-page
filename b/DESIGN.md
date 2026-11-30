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

<!-- impeccable:design-map -->
Name: Behow (variant B)
Colors: primary: ink #0f1d19; secondary: evergreen #135443; tertiary: apricot #f2aa6b; neutral: ground #f1f4f2; primary: ink-hover #24352f; secondary: evergreen-tint #e2ece7 (+10 more in the sidecar)
Fonts: Inter Tight (display, headline, headline-sm, step, title, wordmark); Inter (lead, body, button); IBM Plex Mono (label)
Spacing: gutter 24px, chapter clamp(96px, 9vw, 136px), beat clamp(20px, 2.5vw, 32px), title-to-content 56px, wrap 1312px, nav-height 72px
Radius: inner 5px, btn 6px, sm 8px, inset-video 10px, video 12px, window 14px, photo 16px, card 18px, panel 28px, panel-phone 20px, full 50%
North Star: "The Production Desk"
Rules:
- The Ink Is The Action Rule. On light surfaces every primary action is a Production Ink button with white text.
- The One Green Rule. Every dark surface uses the same Evergreen.
- The Warm Light Rule. Apricot marks selection, warmth and success: the chosen tab, the button on dark, list marks, the in-progress dot, the result chip.
- The One Weight Rule. Headings are Inter Tight 500 with negative tracking (-0.01 to -0.035em).
- The Split Headline Rule. The grey-then-black headline is the page's signature title device.
- The Measurement Rule. Mono uppercase is for measurements and labels attached to content.
- The Floating Things Rule. Cards, panels and the colour field never carry shadows.
Elevation:
- Lift: 0 1px 2px rgba(15, 29, 25, .06), 0 12px 32px -8px rgba(15, 29, 25, .16)
- Feature screen: 0 24px 60px -20px rgba(0, 0, 0, .45)
Don't:
- Don't add a dark theme, neon accents or a second green.
- Don't introduce a playful or quirky display face, or set headings bold.
- Don't put a mono label above a heading as an eyebrow.
- Don't add vertical padding to individual sections; it stacks into uneven gaps.
- Don't use the split grey-and-black headline more than twice on a page.
- Don't spread apricot into large fields beyond the selected tab.
- Don't add a second scroll-triggered animation; the status card is the one moment.
Do:
- Do make every primary action a Production Ink (#0f1d19) button with a 6px radius on light surfaces, and an Apricot (#f2aa6b) button on Evergreen.
- Do use Evergreen (#135443) for every dark surface.
- Do keep headings in Inter Tight 500 with negative tracking (-0.01 to -0.035em).
- (+4 more)
Full: .impeccable/design-full.md (read a section when you need its detail)
