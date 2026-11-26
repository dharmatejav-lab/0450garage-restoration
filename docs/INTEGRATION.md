# Integrating into the main 0450 Garage site

The plan is one main **0450 Garage** site that links to each venture (accessories, restoration and future ideas). This page is built so it can be moved in easily.

## Why it's easy to merge

- **Scoped CSS:** every rule starts with `.g450`, so it won't affect the main site's styles.
- **Scoped JS:** the script is wrapped in an IIFE and only touches elements inside `#g450-root`.
- **No dependencies:** there are no frameworks, CDNs or build tools.

## Option 1: Link to it (simplest)

Deploy this repo on its own (e.g. GitHub Pages or a `restoration.0450garage.in` subdomain) and add a card or link to it on the main site.

## Option 2: Separate page on the main site

Copy `index.html` into the main site as `/restoration/index.html` and move the images into the main site's assets folder.

## Option 3: Embed as a section

1. Copy the `<style>` block into the main site's CSS (or keep it inline).
2. Copy everything from `<div class="g450" id="g450-root">` to its closing `</div>`.
3. Copy the `<script>` block and place it after that markup.
4. If the main site already has a sticky header, delete the `<nav class="nav">` block here.

## Option 4: React / Next.js (if the main site uses it)

Turn each `<section>` into a component and move `CONFIG` and `PARTS` into a `data/restoration.ts` file. The CSS can go in a CSS module, keeping the `.g450` prefix.
