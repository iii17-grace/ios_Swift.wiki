* `var indexL: Int = 0`:claim a variable with **Int**;  

* `indexL = Int.random(in:1...6)`: generate a random **Int** from 1 to 6 by "...";  

*  `print(indexL)`: when running the project, check whether the action did as the code shows in console by print;  

* `var str = "hello"`: if the variable can be clearly recognised after "=", it don't need to claim the variable as the first line shows, the same as `var indexL = 0`;  

* **command delete**: when move the mouse on the last of current line, it can delete the whole line;  

* **command shift enter**: when open a **background** not **create a project** on Xcode, can run the pure code without UIview or simulator;  

* `let name = "grace"`: is same as **final string**, the value of which **let** claims cannot be changed = cannot **assign** to value that 'name' is **constant**, it needs less and less and less storage than ordinary variables;   
  so we can claim the variable as **let** at the beginning, if we need to change its value, then change it;      

* `let fullName = "\(name) liu"`: "name" is another varible with let which contains the value of "grace";

* `let flag: Bool = false`: **Bool** not boolean;  

* `let mini = 3.14`: will be **double**, because it will directly recognise it as double, but if we do not know the details of this variable, we should claim **double** though;    

* `diceImageViewL.image = UIImage(named = "dice-\(indexL)": change diceimageViewL's imageView into dice-X;   

* `let diceArray = ["dice-1", "dice-2", "dice-3", "dice-4", "dice-5", "dice-6"]`: an array with String;   
  `diceImageViewL.image = UIImage(named = diceArray[indexL]`;   

* `func methodName() {}`: claim a function;   

* `override func motionEnded(_ motion: UIEvent.EventSubtype, with event: UIEvent?) {code}`: Tells the receiver that a motion event has ended.  
   motion:   
   An event-subtype constant indicating the kind of motion. A common motion is shaking, which is indicated by UIEvent.EventSubtype.motionShake. 
    
   event:   
   An object representing the event associated with the motion. 

*


