# Ex09 Event Registration Web Application
## Date:5/12/2026

## AIM:
To design, develop and deploy a web application for event registration.

## DESIGN STEPS:

### Step 1:
Create a new frame.

### Step 2:
Select any one preset size of your choice.

### Step 3:
Select the shapes you need.

### Step 4:
Import images as needed.

### Step 5:
Create pages based on your need and link them.

### Step 6:

Validate the HTML and CSS code.

### Step 6:

Publish the website in the given URL.

## DESIGN TOOL:
Figma

## CODE:
```
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="styleguide.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="iphone" ><img class="images" src="img/images-1.png" />
<img class="logo" src="img/logo-1.png" />
<img class="img" src="img/images-4.png" />
<button class="button" ><div class="text-wrapper" >LOGIN</div></button>
<button class="div" ><div class="text-wrapper" >REGISTER</div></button></div>
</body>
</html>


globals.css
@import url("https://cdnjs.cloudflare.com/ajax/libs/meyer-reset/2.0/reset.min.css");
* {
  -webkit-font-smoothing: antialiased;
  box-sizing: border-box;
}
html,
body {
  margin: 0px;
  min-height: 100%;
}
/* a blue color as a generic focus style */
button:focus-visible {
  outline: 2px solid #4a90e2 !important;
  outline: -webkit-focus-ring-color auto 5px !important;
}
a {
  text-decoration: none;
}
/* @FONTWARNING[{"type": "restricted", "family": "Inter", "weight": "400", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter";
  src: local("Inter");
}

style.css
.iphone {
  background-color: #ffffff;
  width: 100%;
  min-width: 402px;
  min-height: 874px;
  position: relative;
}

.iphone .images {
  top: 0;
  left: 0;
  width: 402px;
  height: 874px;
  aspect-ratio: 0.56;
  position: absolute;
  object-fit: cover;
}

.iphone .logo {
  position: absolute;
  top: 54px;
  left: calc(50.00% - 188px);
  width: 377px;
  height: 57px;
  aspect-ratio: 6.65;
  object-fit: cover;
}

.iphone .img {
  top: 144px;
  left: calc(50.00% - 135px);
  width: 269px;
  height: 259px;
  aspect-ratio: 1.04;
  position: absolute;
  object-fit: cover;
}

.iphone .button {
  all: unset;
  box-sizing: border-box;
  height: 80px;
  top: 436px;
  background-color: #c416b2;
  border-color: #1d20dc;
  display: flex;
  width: 182px;
  align-items: center;
  justify-content: center;
  gap: var(--size-space-200);
  padding: var(--size-space-300);
  position: absolute;
  left: 111px;
  border-radius: var(--size-radius-200);
  overflow: hidden;
  border: 1px solid;
}

.iphone .text-wrapper {
  position: relative;
  width: fit-content;
  font-family: var(--single-line-body-base-font-family);
  font-weight: var(--single-line-body-base-font-weight);
  color: var(--color-text-brand-on-brand);
  font-size: var(--single-line-body-base-font-size);
  letter-spacing: var(--single-line-body-base-letter-spacing);
  line-height: var(--single-line-body-base-line-height);
  white-space: nowrap;
  font-style: var(--single-line-body-base-font-style);
}

.iphone .div {
  all: unset;
  box-sizing: border-box;
  height: 74px;
  top: 581px;
  background-color: #e828c4;
  border-color: var(--color-border-brand-default);
  display: flex;
  width: 182px;
  align-items: center;
  justify-content: center;
  gap: var(--size-space-200);
  padding: var(--size-space-300);
  position: absolute;
  left: 111px;
  border-radius: var(--size-radius-200);
  overflow: hidden;
  border: 1px solid;
}


styleguide.css
:root {
  --single-line-body-base-font-family: "Inter", Helvetica;
  --single-line-body-base-font-weight: 400;
  --single-line-body-base-font-size: 16px;
  --single-line-body-base-letter-spacing: 0px;
  --single-line-body-base-line-height: 100%;
  --single-line-body-base-font-style: normal;
  --color-text-brand-on-brand: var(--color-primitives-brand-100);
  --color-border-brand-default: var(--color-primitives-brand-800);
  --size-space-200: 8px;
  --size-space-300: 12px;
  --size-radius-200: 8px;
  --color-primitives-brand-100: rgba(245, 245, 245, 1);
  --color-primitives-brand-900: rgba(30, 30, 30, 1);
  --color-primitives-brand-800: rgba(44, 44, 44, 1);
}

/*

To enable a theme in your HTML, simply add one of the following data attributes to an HTML element, like so:

<body data-color-mode="SDS-light">
    <!-- the rest of your content -->
</body>

You can apply the theme on any DOM node, not just the `body`

*/

[data-color-mode="SDS-light"] {
  --color-text-brand-on-brand: var(--color-primitives-brand-100);
  --color-border-brand-default: var(--color-primitives-brand-800);
}

[data-color-mode="SDS-dark"] {
  --color-text-brand-on-brand: var(--color-primitives-brand-900);
  --color-border-brand-default: var(--color-primitives-brand-100);
}

```

## OUTPUT:
![alt text](<Screenshot 2026-12-13 100337.png>)

## RESULT:
The program to design, develop and deploy a web application for event registration is completed successfully.
