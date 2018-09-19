`move` is a chat command added by [Squadcontrol](https://github.com/Xiaminou/Empires-Server-Config/wiki/Squadcontrol), it allows commanders to give a move order to a squad. Additionally as a Squad Leader you can use this command to give a move order to your squad.  
`move` also moves the targeted players' view to where the move order is.  
Alternatively you can use [`freelook`](https://github.com/Xiaminou/HardcoreEmpires/wiki/freelook) to navigate the map and then use `move` to give the order where you're looking.
***
Commander Syntax: `/move @"squad" "coordinates"-"digit"`  
Squadleader Syntax: `/move "coordinate"-"digit"`   
* `"squad"` is any letter. You can chain multiple squads.
* `"coordinates"` is map coordinates and `"digit"` is 1 to 9.  
  * each map square is divided in 9 areas corresponding to the digit after the coordinate:  
     ![](https://i.imgur.com/HilkfzV.png)
***
Examples:
* `/move @a A1-3` will send alpha squad a move order to the top right corner of the A1 square.  
* `/move @a @b A1-3` will send alpha and bravo squads a move order to the top right corner of the A1 square.  
* `/move A1-3` will send your squad a move order to the top right corner of the A1 square. 

 
![](https://i.imgur.com/R0GcFYn.png)