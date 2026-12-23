# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/testimonials-grid-section-Nnw6J7Un7). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshots](#screenshots)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
    - [Achievements](#achievements)
    - [Challenges](#challenges)
    - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)  
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

A responsive testimonials grid built with semantic HTML5 and a mobile-first CSS approach, scaling from a single-column Flexbox stack on mobile to a 2-column tablet grid and an asymmetric 4-column desktop layout using CSS Grid.


### The challenge

Users should be able to:
- View the optimal layout for the site depending on their device's screen size

### Screenshots

#### Mobile
![Screenshot](./images/mobile-state.jpg)
#### Tablet
![Screenshot](./images/tablet-state.jpg)
#### Desktop
![Screenshot](./images/desktop-state.jpg)

### Links

- Solution URL: [GitHub repo](https://github.com/Acemeistre/FEM_Testimonials-grid-section/)
- Live Site URL: [Live site](https://acemeistre.github.io/FEM_Testimonials-grid-section/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid

### What I learned

#### Achievements
- Using `<figure>`, `<figcaption>`, `<blockquote>`, and a `.visually-hidden` `<h1>` so screen readers can navigate the testimonials cleanly without extra wrapper `<div>`s.
- Using a 2-column CSS Grid inside `<figcaption class="author">` to align the avatar alongside the stacked name and verified status.
- Clean CSS selectors with `:is()` and `:nth-child()`, which kept the HTML free of repetitive classes, by targeting specific cards with `:nth-child()` and grouping shared typography color rules with the modern `:is()` pseudo-class.

#### Challenges
- Ran into issues where comma-separated selectors like `.testimonial:nth-child(1) .name, h2` accidentally targeted every `<h2>` on the page, and learning how `:is()` keeps the parent scope intact.
- Discovering that `align-items: center` from the mobile Flexbox layout carried over into the tablet CSS Grid media query (preventing shorter cards like Jeanette's from stretching to full row height) and fixing it with `align-items: stretch`.
- Accidentally wiping out the purple background color on the first card when adding the quotation SVG with `background`, and fixing it by switching to `background-image`.

#### Continued development
- Exploring how to define card-level variables (e.g., --card-bg, --card-text) to cut down on repetitive color rules across `:nth-child()` blocks.
- Moving into Junior-level interactive challenges (like form validation and DOM manipulation) and practicing writing JavaScript logic from scratch without relying on AI-generated code.
- Joining team coding projects (like Chingu or Frontend Mentor study groups) to practice Git branching, pull requests, and working alongside other developers.

### Useful resources
- [W3Schools](https://www.w3schools.com) - Quick syntax reference for CSS pseudo-classes like `:is()`, and `:nth-child()`.
- [CSS-Tricks](https://css-tricks.com) - Helpful visual guide for building and aligning responsive layouts with Flexbox and CSS Grid.


### AI Collaboration

- Tools used - Google AI.
- Used for - debugging and brainstorming solutions.

## Author

- Website - [Glenn Niblett](https://acemeistre.github.io/Glenn-Portfolio/)
- Frontend Mentor - [@Acemeistre](https://www.frontendmentor.io/profile/Acemeistre)
- Twitter - [@Acemeistre](https://x.com/Acemeistre)
