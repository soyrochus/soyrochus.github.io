# Working on soyrochus.github.io

This is Iwan van der Kleijn’s personal site, published publicly at
[soyrochus.github.io](https://soyrochus.github.io/) through GitHub Pages.
Pages serves the root of `main` directly. Keep `.nojekyll` in place. The site
uses plain HTML and CSS with no build step or package manager.

## Design articles around the visuals

Use [the first article](articles/agent-native-software.html) as the visual
reference. Aim for a **minimalist, colorful design inspired by Google Material
Design**. A reader scanning the headings, graphics and captions should be able
to follow the argument.

- Open with a bold headline, a short introduction and an original illustration
  that shows the central idea. Stack them on narrow screens.
- Choose a graphic for the question the reader needs to answer. Use a diagram
  for relationships, a sequence for a process, aligned bars for quantities or
  a table for exact comparisons. Give the graphic room to do the explaining.
- Label elements directly. Use captions to explain what matters and prose to
  add context, evidence or caveats. Give charts units and sources. Distinguish
  measured results from illustrative examples.
- Prefer responsive inline SVG and semantic HTML. Give meaningful SVGs a
  linked `<title>` and `<desc>` via `aria-labelledby`. Pair color with labels or
  shapes so the meaning survives without color.

### Typography, layout and color

- **Ubuntu is the default font**, including for SVG labels. Load it through
  Google Fonts as in the reference. Use `Ubuntu, system-ui, sans-serif` with
  16px body text, about 1.6 line height and bold, fluid headings.
- Use generous whitespace, short lines of prose and wide figures. Group related
  content on white surfaces with fine borders, soft shadows and rounded corners
  (24px on large panels).
- Use a cool background (`#f4f6fb`), dark ink (`#17243a`) and muted secondary
  text (`#52647a`). Use blue for links and primary emphasis. Give each category
  a consistent accent across diagrams, labels and callouts.

| Color | Accent | Light background |
| --- | --- | --- |
| Blue | `#245bce` | `#e7efff` |
| Teal | `#007e70` | `#ddf6f0` |
| Purple | `#7350b9` | `#f0e9ff` |
| Orange | `#a65108` | `#fff0d9` |
| Rose | `#ae3e63` | `#fce7ee` |

## Write plainly and precisely

Use plain English or plain Spanish as requested by the author. Match the
page’s `lang` attribute (`en` or `es`), navigation, captions and diagram labels
to that choice. Respect the reader’s intelligence. Keep technical terms when
they carry meaning, explain unfamiliar ones in context and preserve important
distinctions and uncertainty. Cut repetition before cutting substance.

## Add and check an article

1. Create a self-contained `articles/<slug>.html` with embedded styles and
   graphics, a descriptive title and a meta description.
2. **Every article must link back to the homepage.** Put a visible
   `<a href="../index.html">← Home</a>` in the top navigation. Use “← Inicio”
   in Spanish. The reference article’s `#top` link stays on the same page.
3. Add a card to [index.html](index.html) with the date, linked headline,
   short summary and a graphic that echoes the article.
4. Run `python3 -m http.server 8000` from the repository root. Start at
   [localhost:8000](http://localhost:8000/), follow the card and return using
   the home link. Check keyboard focus and figure legibility on desktop and
   mobile layouts.
