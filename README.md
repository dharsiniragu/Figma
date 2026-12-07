# Ex08 Event Registration Web Application
## Date:07.12.2026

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
<div class="android-medium" ><img class="sec-logo" src="img/sec-logo-01as-2048x412-1.png" />
<div class="ellipse" ></div>
<div class="text-wrapper" >PASSWORD :</div>
<p class="USERNAME" ><span class="span" >USERNAME </span>
<span class="text-wrapper-2" >:</span></p>
<div class="div" >LOGIN</div>
<div class="rectangle" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="text-wrapper-3" >CANCLE</div>
<div class="text-wrapper-4" >LOGIN</div></div>
</body>
</html>

style.css
.android-medium {
  background-color: #406559;
  overflow: hidden;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .sec-logo {
  position: absolute;
  top: 64px;
  left: 5px;
  width: 667px;
  height: 134px;
  aspect-ratio: 4.97;
}

.android-medium .ellipse {
  position: absolute;
  top: 260px;
  left: 97px;
  width: 484px;
  height: 486px;
  background-color: #d9d9d9;
  border-radius: 242px / 243px;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 527px;
  left: 145px;
  width: 190px;
  font-family: "Host Grotesk-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .USERNAME {
  position: absolute;
  top: 394px;
  left: 148px;
  width: 184px;
  font-family: "Host Grotesk-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .span {
  font-family: "Host Grotesk-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
}

.android-medium .text-wrapper-2 {
  font-size: 36px;
}

.android-medium .div {
  position: absolute;
  top: 301px;
  left: 261px;
  font-family: "Holtwood One SC-Regular", Helvetica;
  font-weight: 400;
  color: #000000;
  font-size: 36px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle {
  position: absolute;
  top: 449px;
  left: 153px;
  width: 358px;
  height: 55px;
  background-color: #636f6c;
}

.android-medium .rectangle-2 {
  position: absolute;
  top: 581px;
  left: 156px;
  width: 358px;
  height: 59px;
  background-color: #636f6c;
}

.android-medium .rectangle-3 {
  position: absolute;
  top: 780px;
  left: 206px;
  width: 126px;
  height: 47px;
  background-color: #d9d9d9;
}

.android-medium .rectangle-4 {
  position: absolute;
  top: 780px;
  left: 388px;
  width: 118px;
  height: 47px;
  background-color: #d9d9d9;
}

.android-medium .text-wrapper-3 {
  position: absolute;
  top: 790px;
  left: 408px;
  width: 77px;
  font-family: "Host Grotesk-Regular", Helvetica;
  font-weight: 400;
  color: #d42525;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .text-wrapper-4 {
  position: absolute;
  top: 790px;
  left: 240px;
  font-family: "Host Grotesk-Regular", Helvetica;
  font-weight: 400;
  color: #da2d2d;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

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
<div class="android-medium" ><div class="text-wrapper" >PSYCHOLOGY EVENT</div>
<p class="element-mind-matters" >1. Mind Matters<br/><br/>2. Know Your Mind<br/><br/>3. Unmuted Minds<br/><br/>4. Stress Buster Day<br/><br/>5. The Emotion Lab<br/><br/>6. Brain Games Challenge<br/><br/>7. Dear Diary<br/><br/>8. Confidence Bootcamp<br/><br/>9. Kindness Week<br/><br/>10. Dream &amp; Vision Board Day</p>
<img class="images" src="img/images-2-1.png" /></div>
</body>
</html>
style.css
.android-medium {
  background-color: #b37467;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 69px;
  left: 38px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #000000;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .element-mind-matters {
  position: absolute;
  top: 148px;
  left: 50px;
  transform: rotate(-0.09deg);
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 24px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .images {
  position: absolute;
  top: 0;
  left: 460px;
  width: 240px;
  height: 840px;
  aspect-ratio: 0.56;
  object-fit: cover;
}

html
    <!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><div class="text-wrapper" >EVENT REGISTRATION FORM</div>
<div class="div" >FILL THE FORM</div>
<p class="NAME-GENDER-AGE-REG" >NAME&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:<br/><br/><br/>GENDER&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:<br/><br/><br/>AGE&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;:<br/><br/><br/>REG.NUMBER&nbsp;&nbsp;&nbsp;&nbsp;:<br/><br/><br/>DEPARTMENT&nbsp;&nbsp; :<br/><br/><br/>MOBILE NO.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :<br/><br/><br/>EMAIL ID&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :<br/><br/><br/>EVENT REG.&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; :<br/><br/><br/>DATE &amp; TIME&nbsp;&nbsp;&nbsp;&nbsp; :</p>
<div class="rectangle" ></div>
<div class="rectangle-2" ></div>
<div class="rectangle-3" ></div>
<div class="rectangle-4" ></div>
<div class="rectangle-5" ></div>
<div class="rectangle-6" ></div>
<div class="rectangle-7" ></div>
<div class="rectangle-8" ></div>
<div class="rectangle-9" ></div>
<img class="images" src="img/images-1.png" /></div>
</body>
</html>

style.css
.android-medium {
  background-color: #b383ab;
  overflow: hidden;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  position: relative;
}

.android-medium .text-wrapper {
  position: absolute;
  top: 33px;
  left: 25px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #671d17;
  font-size: 32px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .div {
  position: absolute;
  top: 81px;
  left: 364px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 15px;
  letter-spacing: 0;
  line-height: normal;
  white-space: nowrap;
}

.android-medium .NAME-GENDER-AGE-REG {
  position: absolute;
  top: 150px;
  left: 80px;
  width: 158px;
  font-family: "Inter-SemiBold", Helvetica;
  font-weight: 600;
  color: #ffffff;
  font-size: 20px;
  letter-spacing: 0;
  line-height: normal;
}

.android-medium .rectangle {
  top: 138px;
  left: 250px;
  width: 256px;
  height: 40px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .rectangle-2 {
  top: 217px;
  left: 251px;
  width: 135px;
  height: 44px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .rectangle-3 {
  top: 291px;
  left: 251px;
  width: 90px;
  height: 39px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .rectangle-4 {
  top: 360px;
  left: 250px;
  width: 255px;
  height: 40px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .rectangle-5 {
  top: 423px;
  left: 250px;
  width: 176px;
  height: 46px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .rectangle-6 {
  top: 499px;
  left: 250px;
  width: 311px;
  height: 46px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .rectangle-7 {
  top: 578px;
  left: 250px;
  width: 431px;
  height: 45px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .rectangle-8 {
  top: 653px;
  left: 248px;
  width: 356px;
  height: 45px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .rectangle-9 {
  top: 713px;
  left: 248px;
  width: 198px;
  height: 46px;
  position: absolute;
  background-color: #d9d9d9;
}

.android-medium .images {
  position: absolute;
  top: 33px;
  left: 525px;
  width: 156px;
  height: 156px;
  aspect-ratio: 1;
  object-fit: cover;
}
html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<meta charset="utf-8" />
<link rel="stylesheet" href="globals.css">
<link rel="stylesheet" href="style.css">
</head>
<body>
<div class="android-medium" ><img class="sec-logo" src="img/sec-logo-01as-2048x412-1.png" />
<img class="images" src="img/images-3-1.png" />
<p class="text-wrapper" >Thank you for registering for our psychology event! We are thrilled to have you join us as we explore fascinating insights into the human mind and behavior. Keep an eye on your inbox for the event schedule and access details.!!!!</p></div>
</body>
</html>

css
.android-medium {
  background-color: #983d59;
  overflow: hidden;
  width: 100%;
  min-width: 700px;
  min-height: 840px;
  display: flex;
  flex-direction: column;
}

.android-medium .sec-logo {
  width: 700px;
  height: 141px;
  margin-top: 35px;
  aspect-ratio: 4.97;
  object-fit: cover;
}

.android-medium .images {
  margin-left: 184px;
  width: 313px;
  height: 418px;
  margin-top: 21px;
  aspect-ratio: 0.75;
  object-fit: cover;
}

.android-medium .text-wrapper {
  margin-left: 76px;
  width: 594px;
  height: 517px;
  margin-top: 41px;
  font-family: "Holtwood One SC-Regular", Helvetica;
  font-weight: 400;
  color: #ffffff;
  font-size: 14px;
  letter-spacing: 0;
  line-height: normal;
}




```

## OUTPUT:
<img width="686" height="812" alt="Screenshot 2026-12-07 143318" src="https://github.com/user-attachments/assets/c27cf3ef-70ce-45d1-8c64-afc86492fa9c" />
<img width="678" height="773" alt="image" src="https://github.com/user-attachments/assets/e0a619dc-8b4c-4ec5-9b61-add01f5d2b45" />
<img width="680" height="787" alt="image" src="https://github.com/user-attachments/assets/06e55d41-a94e-41bd-a9ef-aa783ebc0229" />
<img width="690" height="781" alt="image" src="https://github.com/user-attachments/assets/bcb8470c-67f7-4cff-a54e-64ce7935ea36" />


## RESULT:
The program to design, develop and deploy a web application for event registration using Figma UI tool is completed successfully.
