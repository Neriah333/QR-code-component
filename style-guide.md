# Front-end Style Guide

## Layout

The designs were created to the following widths:

- Mobile: 375px
- Desktop: 1440px

> 💡 These are just the design sizes. Ensure content is responsive and meets WCAG requirements by testing the full range of screen sizes from 320px to large screens.

## Colors

- White: hsl(0, 0%, 100%)

- Slate 300: hsl(212, 45%, 89%)
- Slate 500: hsl(216, 15%, 48%)
- Slate 900: hsl(218, 44%, 22%)

## Typography

### Body Copy

- Font size (paragraph): 15px

### Font

- Family: [Outfit](https://fonts.google.com/specimen/Outfit)
- Weights: 400, 700

> 💎 This is a free+ challenge. So, if you want to see all the design details and practice working with professional tools like Figma, you can download the design file from where you downloaded the starter code.

body {
  
  background-color:hsl(212, 45%, 89%);
}
  

.container {
  display: flex;
  justify-content: center;
  align-items: center;
  
background-color:hsl(0, 0%, 100%);
  border-radius: 10px;
  margin: 10px 50px 10px 50px;
  padding: 10px;
  text-align: center;
  box-sizing: border-box;

}

.card {
   
}

.card-image {
  display: flex; /* To ensure the image inside is handled correctly */
  justify-content: center;
  align-items: center;
  

}
.card-image img {
  display: block;
  width: 275px; /* Make the image take full width of its container */
  height:275px; /* Make the image take full width of its container */
  border-radius: 10px; /* Optional: Add rounded corners to the image */
}
.card-content {
  text-align: center;
  font-family: 'Outfit', sans-serif;
  font-size: 15px;
  padding: 20px;
}
h1 {
  display: flex;
}
