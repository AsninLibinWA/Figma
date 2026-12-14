# Ex08 Event Registration Web Application
## Date:11.12.2026

## AIM:
To design, develop and deploy a web application for event registration using Figma UI tool.

## UI DESIGN TOOL:
Figma

## DESIGN STEPS:

### Step 1:
Use frames to represent screens or sections.

### Step 2:
Add column grids for consistent spacing and alignment.

### Step 3:
Insert shapes, text, buttons, and icons.

### Step 4:
Use Auto Layout for flexible, responsive design.

### Step 5:
Define color, text, and effect styles globally for consistency.

### Step 6:
Name layers logically and group related elements.

### Step 6:
Link frames to show navigation or interactions.

### Step 7:
Select the specific frame while generating code using Anima plugin.

## CODE:
```
Page 1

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
<div class="android-compact" ><img class="logo" src="img/logo-1.png" />
<img class="rectangle" src="img/rectangle-1.png" />
<p class="cricket-event" ><span class="text-wrapper" >Cricket event</span></p>
<img class="text-on-path" src="img/text-on-path.png" />
<div class="div" ></div>
<div class="text-wrapper-2" >Login</div>
<div class="text-wrapper-3" >Register</div>
<img class="vecteezy-batsman" src="img/vecteezy-batsman-playing-cricket-cricket-competition-logo-stylized-12188417-2.png" />
<img class="img" src="img/vecteezy-batsman-playing-cricket-cricket-competition-logo-stylized-12188417-1.png" /></div>
</body>
</html>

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
/* @FONTWARNING[{"type": "restricted", "family": "Work Sans-BoldItalic", "weight": "700", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Work Sans-BoldItalic";
  src: local("Work Sans-BoldItalic");
}


.android-compact {
  background-color: #e9d0ea;
  width: 100%;
  min-width: 746px;
  min-height: 917px;
  position: relative;
}

.android-compact .logo {
  position: absolute;
  top: 5px;
  left: 11px;
  width: 735px;
  height: 112px;
  aspect-ratio: 6.65;
}

.android-compact .rectangle {
  position: absolute;
  top: 648px;
  left: 194px;
  width: 223px;
  height: 43px;
}

.android-compact .cricket-event {
  position: absolute;
  top: 215px;
  left: 231px;
  width: 217px;
  text-shadow: 0px 4px 4px #00000040;
  -webkit-text-stroke: 1px #1ee118;
  color: #000000;
  font-size: 34px;
  letter-spacing: -0.68px;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .text-wrapper {
  letter-spacing: -0.23px;
}

.android-compact .text-on-path {
  position: absolute;
  top: 256px;
  left: 292px;
  width: 100px;
  height: 100px;
}

.android-compact .div {
  position: absolute;
  top: 782px;
  left: 195px;
  width: 275px;
  height: 72px;
  background-color: var(--color-icon-warning-tertiary);
  border: 1px solid;
  border-color: #000000;
}

.android-compact .text-wrapper-2 {
  position: absolute;
  top: 793px;
  left: 270px;
  width: 104px;
  -webkit-text-stroke: 1px #1611b7;
  font-family: "Work Sans-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 34px;
  letter-spacing: -0.68px;
  line-height: normal;
}

.android-compact .text-wrapper-3 {
  position: absolute;
  top: 646px;
  left: 249px;
  -webkit-text-stroke: 1px #0c1cb2;
  font-family: "Work Sans-BoldItalic", Helvetica;
  font-weight: 700;
  font-style: italic;
  color: #000000;
  font-size: 34px;
  letter-spacing: -0.68px;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .vecteezy-batsman {
  position: absolute;
  top: 295px;
  left: 142px;
  width: 328px;
  height: 328px;
  aspect-ratio: 1;
  object-fit: cover;
}

.android-compact .img {
  position: absolute;
  top: 0;
  left: 0;
  width: 746px;
  height: 917px;
  aspect-ratio: 1;
}

:root {
  --color-icon-warning-tertiary: var(--color-primitives-yellow-600);
  --color-primitives-yellow-600: rgba(191, 106, 2, 1);
}


Page 2


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="text-wrapper" >CRICKET EVENT</div>
<p class="men-year-men" > Men 1st Year<br/><br/>Men 2nd Year<br/><br/>Men 3rd Year<br/> <br/>Men 4rth Year<br/><br/>All men <br/><br/>All Women</p></div>
</body>
</html>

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
/* @FONTWARNING[{"type": "restricted", "family": "Work Sans-BlackItalic", "weight": "900", "style": "italic", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Work Sans-BlackItalic";
  src: local("Work Sans-BlackItalic");
}

.android-compact {
  background-color: #cce0cc;
  width: 100%;
  min-width: 725px;
  min-height: 917px;
  display: flex;
  flex-direction: column;
  gap: 143px;
}

.android-compact .text-wrapper {
  margin-left: 196px;
  width: 267px;
  height: 40px;
  margin-top: 110px;
  font-family: "Work Sans-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #158b56;
  font-size: 34px;
  letter-spacing: -0.68px;
  line-height: normal;
  white-space: nowrap;
}

.android-compact .men-year-men {
  margin-left: 133px;
  width: 234px;
  height: 480px;
  font-family: "Work Sans-BlackItalic", Helvetica;
  font-weight: 900;
  font-style: italic;
  color: #000000;
  font-size: 34px;
  letter-spacing: -0.68px;
  line-height: normal;
}

Page 3


    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-compact" ><div class="text-wrapper" >Event Registration Form</div>
<img class="rectangle" src="img/rectangle-4.svg" />
<div class="div" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-2" >Full name</div>
<div class="text-wrapper-3" >Gender</div>
<div class="text-wrapper-4" >Age</div>
<div class="text-wrapper-5" >Register NUM</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-6" >Department</div>
<div class="rectangle-5" ></div>
<div class="text-wrapper-7" >Mobile Number</div>
<div class="rectangle-6" ></div>
<div class="text-wrapper-8" >Event to Register</div></div>
</body>
</html>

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

/* @FONTWARNING[{"type": "restricted", "family": "Work Sans-BlackItalic"}] */

@font-face {
    font-family: "Work Sans-BlackItalic";
    src: local("Work Sans-BlackItalic");
}




```

## OUTPUT:
![alt text](<Screenshot (73).png>)

## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
