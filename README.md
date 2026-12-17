# Be the Light — author website update

This package updates TWO files in `timberzen/authors`:

- `index.html` — updates **only the Doug R. Thompson author card** to acknowledge both strands; retains Alex Harper, the publisher homepage and Timberzen Substack link.
- `doug-r-thompson/index.html` — presents **Be the Light** as the overarching mission, with two distinct paths: **Inner Transformation** and **Human Advancement**. Preserves book locations and the existing shared root stylesheet. Corrects the repeated `about-title` ID and malformed HTML in the existing About section.

**No book folders or resources URLs are moved.** Existing `style.css` is unchanged. Future books can be added under existing author/book/resources layout without inserting extra strand directories. The author site identifies *The Discovery of Buddhahood* as Published and *Manifesting Buddha* as In development; no technology titles are falsely marked published.

## Install safely through VS Code

1. Open the local repository at `C:\Users\dougt\OneDrive\Documents\GitHub\authors`.
2. First check `git status` and, if the working tree is clean, run `git pull --ff-only origin main`.
3. Review these files against your live local versions; the author content was built from the `main` branch retrieved on 17 December 2026. Do not overwrite newer uncommitted edits.
4. Copy the *contents* of this ZIP into the local `authors` folder, preserving paths.
5. Run:

```powershell
git diff --check
git diff -- index.html doug-r-thompson/index.html
git add index.html doug-r-thompson/index.html
git commit -m "Introduce Be the Light book strands"
git push origin main
```

## Intended URLs

- Publisher: https://timberzen.github.io/authors/
- Author and mission: https://timberzen.github.io/authors/doug-r-thompson/
- Inner Transformation anchor: https://timberzen.github.io/authors/doug-r-thompson/#inner-transformation
- Human Advancement anchor: https://timberzen.github.io/authors/doug-r-thompson/#human-advancement
- Existing Discovery of Buddhahood resource page remains: https://timberzen.github.io/authors/doug-r-thompson/discovery-of-buddhahood/resources/

The GitHub connection in this chat currently provides read access but has previously returned 403 for direct writes; this ZIP is **not deployed**.
