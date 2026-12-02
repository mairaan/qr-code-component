# Frontend Mentor - QR code component solution

This is a solution to the [QR code component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/qr-code-component-iux_sIO_H). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### Screenshot

![](./screenshot.jpg)

### Links

- Solution URL: [https://github.com/mairaan/qr-code-component]
- Live Site URL: [https://mairaan.github.io/qr-code-component/]

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Responsive design (320px to desktop)
- WCAG accessibility best practices

### What I learned

Working on this component helped me strengthen my fundamentals in CSS layout, responsiveness, and accessibility:

- **Centering a card while pinning a footer to the bottom:** Instead of using fixed positioning (which can overlap content on smaller screens), I used Flexbox on the `body` combined with `margin: auto 0` on the card to keep it vertically centered and naturally push the footer down.
- **Responsive sizing without media queries:** Using `width: 100%` with `max-width: 20rem` and avoiding fixed heights allows the card to scale cleanly from `320px` screens up to large desktops without horizontal overflow.
- **Accessibility (WCAG):** Converting font sizes from `px` to `rem`, using unitless `line-height`, adding a proper `<h1>` heading, and writing descriptive `alt` text ensures the component respects user browser settings and works well with screen readers.

### Continued development

In future projects, I want to continue practicing:

- Building more complex responsive layouts with CSS Grid and Flexbox.
- Testing accessibility using browser DevTools, keyboard navigation, and Lighthouse audits.
- Writing cleaner, more maintainable CSS using custom properties and consistent naming conventions.

### Useful resources

- [MDN Web Docs - Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout#flexible_box_layout_in_action) - Helpful reference for understanding alignment and spacing in flex containers.
- [Google Fonts - Outfit](https://fonts.google.com/specimen/Outfit) - Used for loading the project's typography efficiently with <link> tags.

## Author

- LinkedIn - [Maira Andrikopoulou](https://www.linkedin.com/in/maira-andrikopoulou)
- Frontend Mentor - [@mairaan](https://www.frontendmentor.io/profile/mairaan)
