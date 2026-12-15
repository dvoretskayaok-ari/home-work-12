# Homework 12 — Final Web Project

## Project Goal
Create a new final web project based on the mockup provided by the instructor.

## Technologies Used
* **HTML5** (`<meta name="viewport" content="width=device-width, initial-scale=1.0">`)
* **SCSS / CSS3** (modular @use structure, @include, @mixin, CSS custom properties :root, Flexbox, CSS Grid, relative units %, rem, vw, functions clamp(), min(), and max(), media queries @media, transition, states :hover / :focus / :focus-visible, and the @media (prefers-reduced-motion: reduce) rule)
* **BEM** — class organization based on the Block-Element-Modifier methodology.
* **GitHub Pages** — for publishing the finished webpage.

## Working with the compilation tool ([Sass](https://sass-lang.com/) / SCSS → `css/style.css`)
* Ensure that **Sass** is installed on your system.
* Run the compilation in watch mode (`--watch`) so that any edits to `.scss` files automatically update `css/style.css`: `sass scss/style.scss css/style.css --watch`

## Note:
* Final web project for Module 1. The layout is implemented using Flexbox and CSS Grid with `gap`; the necessary styles are organized into SCSS modules. Compilation tool: Live Sass Compiler (Dart Sass) in Visual Studio Code. Tested browsers and screen widths: 1440px, 768px, and 360px. Results of responsiveness and resource checks following publication: The layout adapts via media queries; relative units and `max-width: 100%` (for images) are applied; interactive elements feature smooth transitions; the `prefers-reduced-motion` preference is supported; and there is no unwanted horizontal scrolling.

## Publication
* **GitHub Pages:**
https://dvoretskayaok-ari.github.io/home-work-12/