# Gabriel Lima’s site

A single page, in English, that says who Gabriel is and what he builds now: real products with AI agents. It follows the positioning of his LinkedIn profile (Dec 2026): no focus on one industry, PIKI as the only named project.

## Reference

Inspired by [Arian Adeli’s site](https://arianadeli.com/): a narrow column, small round portrait, name, then a lead sentence ("I build real products with AI agents, from first idea to production.") and a few short first-person paragraphs with linked names shown as inline chips. Not copied: dark theme, a lead sentence, no logos inside the chips, no newsletter form.

## Design

- Two themes. It follows the visitor's system setting and a round button next to the portrait switches it; the choice is saved in localStorage.
- Dark: graphite background (`#1b1e22`), near-white headings (`#eef0f2`), light gray body (`#c9ced4`), muted gray for secondary lines (`#8d959e`). Same family as the LinkedIn cover.
- Light: off-white background (`#fafbfc`) with graphite as the text color (`#1b1e22` headings, `#4a5058` body); the blue moves one step deeper (`#0b6bbd`) so it stays readable on white.
- One accent, a light vivid blue (`#7cc4ff`), used only for "AI agents" in the lead and the email link, which is the main action.
- Links are neutral graphite chips; the email chip is the only blue one and fills blue on hover.
- One locally hosted typeface, Manrope. The only icons are the sun and moon on the theme button. No animation beyond hover.
- Static HTML and CSS, no build step. `assets/portfolio/social.jpg` is the 1200×630 preview image, `portrait.jpg` the portrait.
