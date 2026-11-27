# Lectures

Interactive lecture slides, published with GitHub Pages.

Copyright © 2026. All rights reserved. The embedded fonts are distributed under their own licenses; see [FONTS.md](FONTS.md).

## Layout

```
index.html                      home page listing every lecture
classical-cryptography/
    index.html                  the slides
    handout.pdf                 printable handout
```

## Adding a lecture

1. Create a new folder with a short name, for example `public-key-cryptography/`.
2. Put the slides in it as `index.html` (plus any handouts).
3. In the top-level `index.html`, copy one of the `<div class="talk">` blocks and change the folder name, title and description.
4. Upload the changes. The site updates within a minute or two.

The slides for a lecture are then at `https://<username>.github.io/<repository>/<folder>/`.
