# Frontend Mentor - Social links profile solution

![Screenshot of my solution](screenshot.png)

This is my solution to the [Social links profile challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/social-links-profile-UG32l9m6dQ). I used this project to practice building a small responsive profile card, polishing interaction states, and refactoring repeated values into reusable design tokens.

## Table of contents

- [Overview](#overview)
- [My process](#my-process)
- [AI Collaboration](#ai-collaboration)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Links

- Repository URL: [HenriBranken/fem-social-links-profile](https://github.com/HenriBranken/fem-social-links-profile)
- Live Site URL: [GitHub Pages](https://henribranken.github.io/fem-social-links-profile/)

## My process

### Built with

- Semantic HTML5 markup
- SCSS
- CSS custom properties
- Design tokens stored in a separate `_tokens.scss` partial
- Modular SCSS partials for reset, base, and card styles
- Flexbox
- CSS Grid
- Mobile-first workflow
- Git and GitHub

### What I learned

Looking back at the commit history, this project developed in a few clear stages. I started with a rough draft, replaced the default avatar with my own profile image, added a proper screenshot to the README, and then spent time extracting repeated values into a dedicated `_tokens.scss` file. Later on, I cleaned that up further by tokenizing font weights and reorganizing the styling into a more modular Sass structure.

I also got more comfortable with a few CSS techniques while polishing the card:

- using `:focus-visible` together with `:hover` for keyboard-friendly interaction states
- creating gradient text with `background-clip: text` and transparent text fill
- using `filter: grayscale()` to soften the avatar styling
- making the card layout more deliberate by standardizing repeated values into tokens
- splitting a growing stylesheet into `_base.scss` and `_card.scss` partials to make it easier to read and maintain

```scss
:root {
  --space-4: 1rem;
  --size-card-max: 22.5rem;
  --font-weight-bold: 700;
}

.portfolio_card {
  width: var(--size-card-fluid);
  padding-inline: var(--space-4);
  border-radius: var(--radius-sm);
}
```

### Continued development

In future projects, I want to:

- define my spacing and type scale earlier instead of cleaning it up later
- get more confident choosing consistent sizes without relying on trial and error
- keep improving responsive sizing and media query decisions
- get more comfortable configuring my Sass workflow so compiled CSS always lands in the intended output folder
- spend more time polishing accessibility details such as focus states and alt text

### Useful resources

- [MDN Web Docs - CSS custom properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties) - This helped me understand how to move repeated values into reusable tokens.
- [MDN Web Docs - :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/:focus-visible) - This clarified the difference between focus styles for keyboard users and hover styles for mouse users.
- [CSS-Tricks - A Complete Guide to Flexbox](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - This is still one of the most helpful visual references when I need to double-check layout behavior.

## AI Collaboration

I used Codex as a learning and refactoring assistant while working on this project. It helped me think through responsive card sizing, extract my color and layout values into `_tokens.scss`, understand CSS features like `:focus-visible` and gradient text, reorganize the stylesheet into partials such as `_base.scss` and `_card.scss`, and keep this README aligned with the actual work shown in the git history.

What worked well was keeping the questions focused and tackling one small styling problem at a time. The visual decisions still needed my own judgment, especially when choosing the final token values and deciding how polished I wanted the design details to feel.

## Author

- GitHub - [HenriBranken](https://github.com/HenriBranken)
- Frontend Mentor - [@HenriBranken](https://www.frontendmentor.io/profile/HenriBranken)

## Acknowledgments

Thanks to Frontend Mentor for the challenge brief and starter files. This project was also a good reminder that even a small UI becomes easier to manage once the styles have a clear token system behind them and the SCSS files each have one clear responsibility.
