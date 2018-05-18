`!move` or `/move` is a chat command added by [Squadcontrol](https://github.com/Xiaminou/Empires-Server-Config/wiki/Squadcontrol), it allows commanders to give a move order to a squad. Additionally as a Squad Leader you can use this same command to give a move order to your squad.  
Alternatively you can use [freelook](https://github.com/Xiaminou/HardcoreEmpires/wiki/freelook) to navigate the map and then use `/move` to give the order where you're looking.

Commander Syntax: `/assign @"squad" "coordinates"-"digit"`  
Squadleader Syntax: `/assign "coordinate"-"digit"`   
* `"squad"` is a letter, a for alpha, b for bravo etc... 
* `"coordinates"` is map coordinates and "digit" is 1 to 9.  
  * Each map square is divided in 9 areas corresponding to the digit after the coordinate like so:  
    * 1-2-3   
    * 4-5-6   
    * 7-8-9   

Examples:
* `/move @a A1-3` will send alpha squad a move order to the top right corner of the A1 square.  
* `/move A1-3` will send your squad a move order to the top right corner of the A1 square. 
 
![](https://i.imgur.com/R0GcFYn.png)