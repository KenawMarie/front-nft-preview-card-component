# Frontend Mentor - NFT preview card component solution

This is a solution to the [NFT preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U).

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

 

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![](./images/preview-card-component.png)

 

### Links

- Solution URL: [NFT preview card component](https://github.com/KenawMarie/front-nft-preview-card-component)
- Live Site URL: [Live site](https://kenawmarie.github.io/front-nft-preview-card-component/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- CSS positioning
 

### What I learned

In this project i learnt how to tint an image with multiple backgrounds like the active state of the equilibrium image. the code snippet below i found it in css-tricks

```html
    <div class="img">
      <img src="./images/image-equilibrium.jpg" alt="image-equilibrium">
    </div>
```
```css
.main .img:hover::before{
    background: linear-gradient(hsla(178, 100%, 50%, 0.5),hsla(178, 100%, 50%, 0.5)), url(./images/icon-view.svg) ;
  /* the rest of the code */
}
```
 
 

 

### Continued development

I wanna built more projects to improve my skill.

### Useful resources

- [css-tricks](https://css-tricks.com/tinted-images-multiple-backgrounds/) - This is the post i mentioned earlier.

## Author

- Website - [kenaw-github](https://github.com/KenawMarie)
- Frontend Mentor - [@kenawMarie](https://www.frontendmentor.io/profile/kenawMarie) 

 

## Acknowledgments

Thanks to the frontend mentor for this challenge.
