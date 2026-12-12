# Ex09 Event Registration Web Application
## Date:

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
Android Medium - 1

```
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="images" src="img/images-1.png" />
<img class="img" src="img/images-2.png" />
<div class="text-wrapper" >Gaming event</div>
<div class="rectangle" ></div>
<div class="div" ></div>
<div class="text-wrapper-2" >register</div>
<div class="text-wrapper-3" >details</div></div>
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}

style.css
.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 516px;
  min-height: 862px;
  position: relative;
}

.android-medium .images {
  top: 0;
  left: 0;
  width: 516px;
  height: 862px;
  aspect-ratio: 1;
  position: absolute;
  object-fit: cover;
}

.android-medium .img {
  top: 170px;
  left: 162px;
  width: 191px;
  height: 183px;
  aspect-ratio: 1.04;
  position: absolute;
  object-fit: cover;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 353px;
  left: 148px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #72ffe7;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle {
  top: 420px;
  height: 72px;
  background-color: #6be46f;
  position: absolute;
  left: 113px;
  width: 290px;
}

.android-medium .div {
  top: 542px;
  height: 70px;
  background-color: #6fe96f;
  position: absolute;
  left: 113px;
  width: 290px;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 558px;
  left: 195px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #fbf5f5;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 436px;
  left: 204px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #fafafa;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}
```
Android Medium - 2
```
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="img" src="img/078fc8d5039b357bfc69ac1de99a29f6-1.png" />
<div class="text-wrapper" >Registration</div>
<div class="rectangle" ></div>
<div class="div" >Full name</div>
<img class="rectangle-2" src="img/rectangle-4.svg" />
<div class="text-wrapper-2" >Gender</div>
<div class="rectangle-3" ></div>
<div class="text-wrapper-3" >Age</div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-4" >Registration number</div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="rectangle-8" ></div>
<div class="text-wrapper-5" >Register</div>
<div class="text-wrapper-6" >Department</div>
<div class="text-wrapper-7" >Email ID</div></div>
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
/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */

@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}

style.css

.android-medium {
  background-color: #ffffff;
  width: 100%;
  min-width: 514px;
  min-height: 862px;
  position: relative;
}

.android-medium .img {
  position: absolute;
  top: 0;
  left: 0;
  width: 514px;
  height: 862px;
  aspect-ratio: 0.6;
  object-fit: cover;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 27px;
  left: 150px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ffffff;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle {
  position: absolute;
  top: 98px;
  left: 26px;
  width: 221px;
  height: 48px;
  background-color: #d9d9d9;
}

.android-medium .div {
  position: absolute;
  top: 107px;
  left: 26px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-2 {
  position: absolute;
  top: 178px;
  left: 27px;
  width: 221px;
  height: 48px;
}

.android-medium .text-wrapper-2 {
  position: absolute;
  top: 182px;
  left: 26px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-3 {
  position: absolute;
  top: 258px;
  left: 26px;
  width: 220px;
  height: 45px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 262px;
  left: 31px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-4 {
  position: absolute;
  top: 335px;
  left: 26px;
  width: 215px;
  height: 43px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-4 {
  position: absolute;
  top: 347px;
  left: 27px;
  width: 354px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle-5 {
  position: absolute;
  top: 410px;
  left: 29px;
  width: 214px;
  height: 46px;
  background-color: #d9d9d9;
}

.android-medium .rectangle-6 {
  position: absolute;
  top: 515px;
  left: 29px;
  width: 15px;
  height: 8px;
  background-color: #d9d9d9;
}

.android-medium .rectangle-7 {
  position: absolute;
  top: 484px;
  left: 31px;
  width: 206px;
  height: 59px;
  background-color: #d9d9d9;
}

.android-medium .rectangle-8 {
  position: absolute;
  top: 658px;
  left: 237px;
  width: 255px;
  height: 122px;
  background-color: #77df77;
}

.android-medium .text-wrapper-5 {
  position: absolute;
  top: 699px;
  left: 298px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #faf6f6;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-6 {
  position: absolute;
  top: 408px;
  left: 26px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-7 {
  position: absolute;
  top: 492px;
  left: 26px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}
```
Android Medium - 3
```
index.html

    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="images" src="img/images-3.png" />
<div class="text-wrapper" >for registering</div></div>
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

/* @FONTWARNING[{"type": "restricted", "family": "Inter-ExtraBold", "weight": "800", "style": "normal", "allowsCrossOrigin": false}] */
@font-face {
  font-family: "Inter-ExtraBold";
  src: local("Inter-ExtraBold");
}


style.css

.android-medium {
  background-color: #ffffff;
  overflow: hidden;
  width: 100%;
  min-width: 514px;
  min-height: 862px;
  position: relative;
}

.android-medium .images {
  position: absolute;
  top: 0;
  left: 0;
  width: 514px;
  height: 862px;
  aspect-ratio: 1;
  object-fit: cover;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 315px;
  left: 57px;
  width: 644px;
  font-family: "Inter-ExtraBold", Helvetica;
  font-weight: 800;
  color: #ffffff;
  font-size: 64px;
  letter-spacing: 0;
  line-height: normal;
}
```
```
## OUTPUT:
<img width="702" height="906" alt="image" src="https://github.com/user-attachments/assets/6858789f-92dd-4ea9-a702-4aafac044783" />  <img width="495" height="901" alt="image" src="https://github.com/user-attachments/assets/32da268f-42a1-4715-8d89-144effa121f5" />    <img width="508" height="836" alt="image" src="https://github.com/user-attachments/assets/5105fd5e-e8f7-4022-80d5-52add0150f86" />




## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
