* ### A yellow ⚠️ appears when adding icon into AppIcon in Asserts  
  **Reason**: don't worry, it is just a bug on Xcode;   
  **Solution**: just move the icon out of the box, then move back;   

* ### The app icon set "AppIcon" has an unassigned child
  **Reason**: we have no area for this icon, maybe because we have already had a 1024x1024;  
  **Solution**: click the yellow warning ⚠️ icon, just delete;  

* ### Main.storyboard: warning: Auto Layout Localization: Views without any layout constraints may clip their content or overlap other views.  
  **Reason**: the view has no constraints with boards, so if the screen is larger than the size of **ImageView**, the image will not appear entirely;   
  **Solution**: 
