# Frontend Mentor - Four card feature section solution

This is a solution to the [Four card feature section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/four-card-feature-section-weK1eFYK). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Frontend Mentor - Four card feature section solution](#frontend-mentor---four-card-feature-section-solution)
  - [Table of contents](#table-of-contents)
  - [Overview](#overview)
    - [The challenge](#the-challenge)
    - [Screenshot](#screenshot)
    - [Links](#links)
  - [My process](#my-process)
    - [Built with](#built-with)
    - [What I learned](#what-i-learned)
    - [Continued development](#continued-development)
    - [AI Collaboration](#ai-collaboration)
  - [Author](#author)

## Overview

Four card feature section width descriptions and icons.

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Screenshot of the solution](./images/screenshot.png)

### Links

- Solution URL: [GitHub repository](https://github.com/kevinfern225-dot/6.-Four-card-feature-section)
- Live Site URL: [Solution website](https://four-card-feature-section-nine-blond.vercel.app/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS Grid
- Mobile-first workflow

### What I learned

In this project I learned:

- The aria-label attribute for accessibility.

```html
<section class="card-container" aria-label="Features">
```

- The position, content, and inset properties, and the ::before pseudo-element.

```css
.card-container article {
    position: relative;
    overflow: hidden;
}
```

```css
.card-container article::before {
    content: ""; 
    position: absolute;
    inset-block-start: 0;
    inset-inline: 0; 
    height: 4px;
}
```

- More about CSS Grid.

```css
.card-container {
    display: grid; 
    grid-template-columns: repeat(3, 1fr); 
    grid-template-areas: 
        "supervisor team calculator" 
        "supervisor karma calculator"; 
    gap: 1.875rem; 
    align-items: center;
}
```

```css
.supervisor {
    grid-area: supervisor;
}
```

### Continued development

For my future projects, I want to create more complex designs using CSS Flexbox, more about CSS Grid and responsive design using media queries, more about accesibility. Implement interactivity with JavaScript and other technologies.

### AI Collaboration

The artificial intelligence Gemini was used as a guide and tutor to address issues related to HTML semantic tags, accessibility techniques, responsive design using media queries, and error detection.

## Author

- GitHub - [kevinfern225-dot](https://github.com/kevinfern225-dot)
- Frontend Mentor - [@kevinfern225-dot](https://www.frontendmentor.io/profile/kevinfern225-dot)