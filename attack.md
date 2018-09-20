`attack` is a chat command added by [Squadcontrol](https://github.com/Xiaminou/Empires-Server-Config/wiki/Squadcontrol), it allows Commanders and Squad Leaders to give attack orders.
`attack` also moves the targeted players' view to where the attack order is.  
Alternatively you can use [`freelook`](https://github.com/Xiaminou/HardcoreEmpires/wiki/freelook) to navigate the map and then use `attack` to give the order where you're aiming.
***
**Syntax:**
* `/attack @"squad" "coordinates"-"digit"`  
  * `"squad"` is any letter. You can chain multiple squads.
  * `"coordinates"` is map coordinates.
  * `"digit"` is 1 to 9.  
* `/attack "coordinate"-"digit"`   
  * `"coordinates"` is map coordinates.
  * `"digit"` is 1 to 9.  
***
**Examples:**
* `/attack @a A1-3` will send alpha squad an attack order to the top right corner of the A1 square.  
  * _You have to be the Commander to use this syntax._
* `/attack @a @b A1-3` will send alpha and bravo squads an attack order to the top right corner of the A1 square.  
  * _You have to be the Commander to use this syntax._
* `/attack @a` will send alpha squad an attack order to where you're aiming.  
  * _You have to be the Commander to use this syntax._
* `/attack A1-3` will send your squad an attack order to the top right corner of the A1 square.  
  * _You have to be Squad Leader to use this syntax._
* `/attack` will send your squad an attack order to where you're aiming.  
  * _You have to be Squad Leader to use this syntax._


 
![](https://i.imgur.com/R0GcFYn.png)  
Each map square is divided in 9 areas corresponding to the digit after the coordinates:  
     ![](https://i.imgur.com/HilkfzV.png)