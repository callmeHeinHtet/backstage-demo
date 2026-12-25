# Backstage

An earlier interactive portfolio by [Hein Htet Soe](https://heinhtetsoe.cc/). The letters of my name hang from the top of the stage. Pull one to set it swinging, then scroll into the type foundry or go straight to a project.

[Launch Backstage](https://callmeheinhtet.github.io/backstage-demo/) · [Visit my current portfolio](https://heinhtetsoe.cc/)

## Two ways to explore

- **On stage** — drag a letter, scroll down and try the interactive scenes. Sound, fullscreen and replay are available from the opening screen.
- **Project index** — open a case study directly. Switch screenshots, enlarge an image and read the engineering notes.

## Run locally

This repository contains the compiled GitHub Pages build. [index.html](index.html) includes the styles, embedded fonts and JavaScript. The opening video lives in `intro.mp4` and case studies load WebP screenshots from [images](images/).

Serve the repository root with Python 3. No build or API key is required.

```sh
python -m http.server 8000 --bind 127.0.0.1
```

Open [localhost:8000](http://127.0.0.1:8000/). Keep the existing filenames when copying the build to another host.

## Quick check

Open **Project index**, choose a project and enlarge its screenshot. Close the enlarged view, then choose another project. Check that the title, screenshot and engineering notes change together.
