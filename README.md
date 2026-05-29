# Typography Exercise — TechPulse

## What is this?

`TechPulse` is a fictional news website. On the surface it looks like a real article page — it has a logo, navigation, headline, article body, sidebar, and footer.

It is, however, a typographic disaster.

Your job is to find every typography problem, explain *why* it is a problem, and fix it in `style.css`.

---

## Setup

```bash
git clone <repo-url>
cd typo-exercise
```

Open `index.html` directly in your browser (no build step needed). Edit `style.css` to make your fixes. Refresh the browser to see changes.

---

## Your task

### Step 1 — Audit (before touching any code)

Read through the page carefully. Write down every typography issue you notice. For each issue, note:
- **Where** on the page it appears
- **What** is wrong
- **Why** it is a problem (readability? hierarchy? accessibility?)

There are issues in **every section** of the page: the navigation, the headline, the article body, the pull quote, the sidebar, and the footer.

### Step 2 — Fix

Fix all the issues you found in `style.css`. Do not change `index.html`.

For every fix, leave a short comment in the CSS explaining what you changed and why. Example:

```css
/* Fixed: body font-size increased from 11px to 16px — minimum comfortable reading size */
font-size: 16px;
```

### Step 3 — Reflection

Write 3–5 sentences (in a comment block at the top of your `style.css`, or in a separate `reflection.md`) answering:

> Which issue surprised you the most, and why does it have such a strong effect on the reading experience?

---

## Topics covered

This exercise touches every topic from the lecture:

| Topic | Where to look |
|---|---|
| Typeface selection | Logo, headline, pull quote, sidebar, body text |
| Kerning & letter-spacing | Navigation, headline, byline, h3 labels |
| Contrast & accessibility | Nearly every text element |
| Line length (measure) | Article body paragraphs |
| Line height (leading) | Body text, pull quote |
| Typographic hierarchy | h1 vs h2 vs h3 vs body vs pull quote |
| Font size | Nav links, byline, footer, pull quote |
| Text alignment | Article body |

---

## Hints

Stuck? Ask yourself these questions:

- Can I read this comfortably without squinting?
- Does the most important information look the most important?
- Does the font *fit* the content and the tone of the page?
- Would someone with low vision be able to read this? (WCAG AA requires a contrast ratio of at least 4.5:1 for normal text)
- How many characters fit on one line of body text? (Aim for 60–75 characters)
- If I cover up the font sizes in DevTools, can I still tell which heading level is which?

---

## Useful tools

- [Contrast checker](https://webaim.org/resources/contrastchecker/) — paste your foreground and background colours
- [Type scale calculator](https://typescale.com/) — visualise a consistent size scale
- Browser DevTools — inspect computed styles and live-edit CSS

---

## Submission

Push your finished branch to the remote and open a pull request. Your PR description should include your audit list from Step 1 and your reflection from Step 3.
