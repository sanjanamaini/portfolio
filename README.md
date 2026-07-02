# Portfolio

A single-page personal portfolio website: a hero section with an animated typed-text tagline (via the Typed.js CDN library), a nav bar, and a "Past Experience" timeline (schooling, intermediate, BTech, "HTML Developer") with icon images. Most of the timeline description text is still Lorem Ipsum placeholder copy, and nav links point to `/` rather than real sections — this is an unfinished draft/practice site, not a polished, ready-to-publish portfolio.

## Tech Stack

- HTML with inline `<style>` CSS (no external stylesheet)
- Typed.js (loaded from `unpkg.com` CDN) for the typewriter text effect
- Google Fonts (Poppins)
- No JavaScript framework, no backend, no build tooling

## Structure

```
index.html                          - single page containing all markup + inline CSS + Typed.js script
dp.png, school.png, intermediate.png,
btech.png, developer.png            - profile/timeline images
style.css                           - present in repo but unused (styling lives inline in index.html)
```

Personal/practice project — content (timeline descriptions, some nav links) is still placeholder and would need to be filled in before this is presented as a finished portfolio.
