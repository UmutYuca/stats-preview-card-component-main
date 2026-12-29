# Frontend Mentor - Stats preview card component solution

This is my solution to the Stats preview card component challenge on Frontend Mentor. Frontend Mentor challenges help improve front-end development skills by building realistic projects.

## Table of contents

- Overview
  - The challenge
  - Screenshot
  - Links
- My process
  - Built with
  - What I learned
  - What tripped me up
  - Continued development
  - AI collaboration
- Author

## Overview

A responsive stats preview card with a heading, a short description, three key statistics and a header image with a purple overlay. The card is stacked on small screens and switches to a two-column layout on larger ones.

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size.

### Screenshot

![Stats preview card component](./screenshot.jpg)

### Links

- Repository URL: [GitHub Repository](https://github.com/UmutYuca/stats-preview-card-component-main)
- Live Site URL: [Live Demo](https://stats-preview-card-component-main-alpha-beige.vercel.app/)

## My process

I worked mobile-first. I wrote the HTML structure, styled the stacked layout, and then added a single media query for the two-column desktop version. The image and the layout change at the same breakpoint (60rem), so the image crop always matches the layout.

### Built with

- Semantic HTML5 markup
- CSS custom properties
- CSS Grid and Flexbox
- Mobile-first workflow
- Responsive images with the <picture> element
- CSS blend modes for the image overlay
- Relative units (rem, em) for sizing and spacing
- Inter and Lexend Deca fonts

### What I learned

_Serving different images with <picture>_

The design uses a different image crop for mobile and desktop. With <picture>, the browser loads only the image it needs. Adding width and height lets it reserve the space before the image loads, which helps prevent layout shifts.

html
<picture class="card-image">

  <source media="(min-width: 60rem)" srcset="./images/image-header-desktop.jpg" width="540" height="446">
  <img src="./images/image-header-mobile.jpg" width="654" height="480" alt="">
</picture>

_Creating a color overlay with mix-blend-mode_

I set the accent color as the background of the image wrapper and blended the image into it, so no extra overlay element was needed.

css
.card-image {
background-color: var(--accent);
}

.card img {
mix-blend-mode: multiply;
opacity: .8;
}

_Naming custom properties by purpose_

I renamed my color variables from descriptions such as --purple-accent to roles such as --accent and --text-body. The names stay correct even if the colors change.

### What tripped me up

_Styling the numbers and labels separately_

The labels are uppercase, but 10k+ needs to keep its lowercase "k". Applying text-transform: uppercase to the whole list item would have changed both. Putting the number and the label in separate elements solved this.

_Matching the desktop layout_

In my first desktop version, the heading was still at its mobile size and the text column did not fill the card height well. I increased the heading size and used align-content: space-between to keep the text at the top and the stats at the bottom.

### Continued development

- Compare font sizes and spacing with the design at every breakpoint, not only the layout.
- Become more confident with Grid alignment properties.
- Keep practicing responsive images.
- Write shorter, purpose-based names for classes and custom properties.

### AI collaboration

I used Claude as a reviewer and learning partner. I wrote the HTML and CSS myself first, then asked for feedback on mistakes, common conventions and possible improvements. I also used it to discuss the breakpoint and design measurements, and to refine the desktop styles.

## Author

- Frontend Mentor - @UmutYuca
- GitHub - @UmutYuca
