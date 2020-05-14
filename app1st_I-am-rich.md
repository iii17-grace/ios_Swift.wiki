* **Assets**: store the pictures;   

* Add a **Label**: click - move - change the text - change the font and text styles as you like;   

* change the details of **View**: click View - background - color  
  color: RGB color - Hex color with '#0000ff', etc. [a color website](https://flatuicolors.com)

* Add an **Image View**: choose **Assets** - move the specific picture into folder **Assets**   
  size inspector: change the width and length, etc.   
  move into **Assets**: which is the same relationship with the first item 'AppIcon'    

* Add an picture: the quality of pictures have been improved by Apple, so the different iPhone has the different abilities to deal with pictures.    
It means iPhone 2/3G/3GS can only deal with 1x that the one ratio pictures,   
iPhone 4/4s/5/5s/6 can deal with 2x,   
more than iPhone 6p with 3x.    
So it is important to upload different pixel size of one pictures to fit with different version iPhones.    

  It is convenient to change the pixel by [this website](https://appicon.co)   
  use this website create 3 different size picture with downloading a **zip**  
  **MENTION**: the basic size should be the same with the picture, like 3x should focus on a picture with size 300x300;   
  then move them into Xcode, it will automatically fill the app box with these three pictures;   

  **addition**: even the picture show in the mainstoryboard is 100x100, that we setted before for the **ImageView**, but in the 1x screen it shows 100x100, in the 2x screen it shows 200x200, etc. That means the picture will show clearly, the number with ?x? is the pixel.   
  
  **content mode**: set the different type for the **ImageView** like whether the picture should **scale the fill** or not;  

* different type for the picture: scale to fill(anyway, fill) / aspect fit(no zip, but judage the ratio);  

* **AppIcon**: move all of the icon pictures into **AppIcon** part, until the line change into blue, then release the mouse, so the pictures will fill into the proper position.  
if there is sth. wrong with yellow!, then just move it out the box and move back again. It is just the bug of Xcode, don't worry.  

* **command B**: just build, no run;  

* initialised device: click the name of the project on the left board - change the device into **universal** or **iphone** or **ipad** as well, **this is for** we don't add icons with ipad appropriate that a warning will appear when build it;  







