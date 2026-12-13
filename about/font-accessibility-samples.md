---
layout: page
title: Accessible Font Samples
permalink: /about/font-accessibility-samples/
---

# Accessible Font Samples

These samples compare the site's current system sans-serif stack with Atkinson Hyperlegible and Source Sans 3. Each option shows the same text so you can compare letterforms and reading rhythm.

<style>
@font-face {
  font-family: "Atkinson Hyperlegible";
  src: url("{{ '/assets/fonts/AtkinsonHyperlegible-Regular.ttf' | relative_url }}") format("truetype");
  font-style: normal;
  font-weight: 400;
  font-display: swap;
}

@font-face {
  font-family: "Source Sans 3";
  src: url("{{ '/assets/fonts/SourceSans3-Variable.ttf' | relative_url }}") format("truetype");
  font-style: normal;
  font-weight: 200 900;
  font-display: swap;
}

.font-samples {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(17rem, 1fr));
  gap: 1rem;
  margin: 1.5rem 0;
}

.font-sample {
  border: 1px solid #6c757d;
  border-radius: 0.5rem;
  padding: 1.25rem;
}

.font-sample h2 {
  font-size: 1.25rem;
  margin-top: 0;
}

.font-sample p {
  font-size: 1.125rem;
  line-height: 1.65;
  max-width: 68ch;
}

.font-sample__glyphs {
  font-weight: 600;
}

.font-sample--system {
  font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
}

.font-sample--atkinson {
  font-family: "Atkinson Hyperlegible", sans-serif;
}

.font-sample--source-sans {
  font-family: "Source Sans 3", sans-serif;
}

@media (max-width: 38rem) {
  .font-samples {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="font-samples">
  <section class="font-sample font-sample--system" aria-labelledby="sample-system">
    <h2 id="sample-system">Current system font</h2>
    <p class="font-sample__glyphs">Il1 | O0 | 5S | rn m</p>
    <p>Reliable public information should be easy to scan, understand, and revisit. Clear spacing and a comfortable line length help readers stay with longer ideas.</p>
  </section>

  <section class="font-sample font-sample--atkinson" aria-labelledby="sample-atkinson">
    <h2 id="sample-atkinson">Atkinson Hyperlegible</h2>
    <p class="font-sample__glyphs">Il1 | O0 | 5S | rn m</p>
    <p>Reliable public information should be easy to scan, understand, and revisit. Clear spacing and a comfortable line length help readers stay with longer ideas.</p>
  </section>

  <section class="font-sample font-sample--source-sans" aria-labelledby="sample-source-sans">
    <h2 id="sample-source-sans">Source Sans 3</h2>
    <p class="font-sample__glyphs">Il1 | O0 | 5S | rn m</p>
    <p>Reliable public information should be easy to scan, understand, and revisit. Clear spacing and a comfortable line length help readers stay with longer ideas.</p>
  </section>
</div>

## What to compare

- How easily you distinguish similar characters, such as uppercase I, lowercase l, and the number 1.
- How comfortable the paragraph feels to read at your usual zoom and text size.
- Whether the font remains clear when you increase browser zoom or use a narrow screen.

No typeface works best for everyone. Font size, spacing, contrast, and the ability to zoom also affect readability. These fonts are hosted locally on this site; their SIL Open Font Licenses are included with the font files in `assets/fonts/`.
