* ### A yellow ⚠️ appears when adding icon into AppIcon in Asserts  
  **Reason**: don't worry, it is just a bug on Xcode;   
  **Solution**: just move the icon out of the box, then move back;   

* ### The app icon set "AppIcon" has an unassigned child
  **Reason**: we have no area for this icon, maybe because we have already had a 1024x1024;  
  **Solution**: click the yellow warning ⚠️ icon, just delete;  

* ### Main.storyboard: warning: Auto Layout Localization: Views without any layout constraints may clip their content or overlap other views.  
  **Reason**: the view has no constraints with boards, so if the screen is larger than the size of **ImageView**, the image will not appear entirely;   
  **Solution**:   

* ### The app identifier "com.iii17-grace.MyStar" cannot be registered to your development team because it is not available. Change your bundle identifier to a unique string to try again.   
  **Reason**: when insert a real iphone into Xcode, and set Bundle identifier, a mistake will appear, which is about the Bundle identifier is not the only one, because we have used it before on a simulator. 
  **Solution**: one way to change Bundle identifier with a different name on app like appname**123**;  
                another for the different version of system on real iphone and Xcode is to change the version of the Xcode project on: general - target - version chosen;  
  
* ### Could not launch iphone   
  **Reason**: because the mac has not been trusted by iphone with the developer identifier;   
  **Solution**: on iphone - general - device management - click apple - trust;  

* ### The picture in **ImageView** cannot be filled to all of box   
  **Reason**: the chosen picture in **Assets** is not the correct size with filled with 1024x1024;   
  **Solution**: when choosing pictures in **canva.com**, try to fill pictures into the whole screen of the 1024x1024;  

* ### The picture in **ImageView** has a board of white  
  **Reason**: the chosen picture in **Assets** is not the only picture type, that means the board of the picture should be null rather than while;  
  **Solution**: use **iconfont** or other tools to deal with the picture, let the board of pictures is null;  

* ### the set name of View cannot be connected to the name in Viewcontroller  
  **Reason**: if I just change the name in the Viewcontroller, the name we set before for the view is not changed, we can open the source code of mainstoryboard which is a xml file, it shows the connection between the view and the code is be setted with the name '1stSet', the action which change in viewcontroller cannot be synatic with the view setting;  
  **Solution**: delete it and reconnect again in **conncection**;  

* ### CANNOT find the class which we have claimed in another .swift file  
  **Reason**: the .swift file has been moved into a folder, NOT a group, so viewcontroller cannot recognise class in another folder;   
  **Solution**: remember add files into group **without** folder;  

* ### Apply type double to float or int, etc.   
  **Reason**: a value of Int cannot do any actions with the value of double;  
  **Solution**: Float(2) / 3 = 0.666666, float can / int, but int cannot / float;  

* ### After clone .zip into our own project, but the .zip is ObjectC   
  **Reason**: we can clone or download a completed project .zip from GitHub, but OC cannot be recognised well by swift, we need do sth,;   
  **Solution**: whatever xcode remind, click yes - deal with it, then in the file(Quizzler-bridging-header.h) add this - `#import "ProgreeHUD.h"   

* ### Leading size,etc.  
  **Reason**: if we just confirm one orientation of a label, the size of this label **may** override other labels, we need to give a lable at least three constraints;  
  **Solution**: we can confirm three constraints or set one constraints as <= a value;  

* ### put two items into one stack view:  
  **Reason**: two items in one stack view should be setted as it has been filled out - alignment and distribution;  
  **Solution**: Alignment(fill) is to set the length of stack view is satify the minimise of the item's one;  
                Alignment(center) is to set its length the same as the maximise one, so all of the items can show entirely;  
                Distribution is to set the height of two items;   

* ### After connecting one view with another one, the items cannot be shown entirely   
  **Reason**: actually, there maybe the problem of updating or bug;   
  **Solution**: I just move one item's position and move back, refresh, run, it goes well.   

* ### This app has attempted to access privacy-sensitive data without a usage description. The app's Info.plist must contain an “NSLocationWhenInUseUsageDescription” key with a string value explaining to the user how the app uses this data   
  **Reason**: When we use the location asked access, there should be a key or discription to tell users that we want to ask for location, if we don't tell users, there is no reasons for device to ask for location;   
  **Solution**: **info.plist** - first one - change into - **privacy location when in use usage description**, then change value into - "a reason about why we want your location, maybe for the weather obtained";    

* ### Exception	NSException *	"Delegate must respond to locationManager:didFailWithError:"	0x0000600002f09050  
  **Reason**: in the newly apple document, there must be a method to deal with error when we ask for the location;   
  **Solution**: 
```swift
func locationManager(_ manager: CLLocationManager, didFailWithError error: Error) {
        print(error)
    }
```

* ### sth. goes wrong when using cocoapods:   
  [Solutions](https://juejin.im/post/5cbd44a85188250a8c22aae8#heading-12)     
  [if no podFile](https://juejin.im/post/5d8891a06fb9a06ad16fafba)   

* ### Expression implicitly coerced from 'Data?' to 'Any' **When we put let weather = JSON(json)   
  **Reason**: we have not give respone a default value, if json is null, how can we deal with it? So the warning appears;   
  **Solution**: we change response into responseJSON to confirm it must be a JSON:  
```swift
AF.request("https://api.openweathermap.org/data/2.5/weather", parameters: paras).responseJSON { response in
            //debugPrint(response)
            if let json = response.value{
                let weather = JSON(json)
                print(weather)
            }
        }   
```

* ### CANNOT switch to another viewcontroller by segue  
  **Reason**: a identifier should be set firstly on segue, but a thread interrupted because the prepare function are not located on a correct position;   
  **Solution**: move prepare method into a correct position, which is after getWeather or has a value sitution;  

* 
 



