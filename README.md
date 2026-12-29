# Design Deluxe

A one-page portfolio design: soft pastel gradients over warm cream, a geometric sans for headlines and monospace uppercase labels.

![The Design Deluxe page: a large headline over soft pastel gradients](.github/images/screenshot.webp)

Plain HTML, CSS and JavaScript. No build step and no dependencies.

## Look and feel

- **Hero:** an animated, blurred gradient of pink, lavender, peach and mint drawn on a canvas. It pauses when off screen and stays still for people who turn off motion.
- **Palette:** blush `#FAEDE6`, peach `#F6DCB4`, soft rose `#EDBFD3`, lavender `#D9C4E2`, pink `#F1A9D0`, tan `#E6C59A`, butter `#F8DCA3`, sand `#E2C08F`, cocoa `#34291A` for text and primary buttons.
- **Type:** Outfit for headings, DM Sans for body text, IBM Plex Mono for labels and buttons (Google Fonts).
- **Components:** pill buttons with arrows, pastel project cards with tech chips, plain lists for smaller items, a career timeline and a gradient contact card.
- **Light only:** the page stays light even when the system uses dark mode.

## Files

| File | What it has |
| --- | --- |
| `index.html` | All content, with sample data from a real portfolio |
| `styles.css` | Color tokens, type, layout, cards and the mobile menu |
| `main.js` | Mobile menu and the hero gradient animation |

To reuse it, replace the text in `index.html` and the blob colors at the top of the gradient code in `main.js`.

## Run locally

```bash
python3 -m http.server 4321
```

Then open http://localhost:4321.
