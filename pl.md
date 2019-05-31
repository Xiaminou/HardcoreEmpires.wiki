`pl` is a chat command added by [Squadcontrol](https://github.com/Xiaminou/Empires-Server-Config/wiki/Squadcontrol), it allows commanders to give players a privilege level to be used alongside [`restrict`](https://github.com/Xiaminou/HardcoreEmpires/wiki/restrict).  `pl` can also be used to display a player's privilege level.
***
**Notes:**
* As long as you are the acting Commander you will ignore chassis restrictions. You can leave the Command Vehicle to build a vehicle as long as no one else enters the Command Vehicle.
* Privilege levels and chassis restrictions are not reset when the acting Commander changes.
* To change chassis restrictions use [`restrict`](https://github.com/Xiaminou/HardcoreEmpires/wiki/restrict).
* To remove (reset to default) a chassis restriction use [`unrestrict`](https://github.com/Xiaminou/HardcoreEmpires/wiki/unrestrict).
* To view the current restriction levels use [`restrictions`](https://github.com/Xiaminou/HardcoreEmpires/wiki/restrictions).
* To reset all privilege and restriction levels use [`rr`](https://github.com/Xiaminou/HardcoreEmpires/wiki/rr).
***
**Syntax:** 
* `/p "player" "privilege level"`  
* `/pl "player" "privilege level"`  
  * `"player"` can be partial or full name.  
  * `"privilege level"` is any number.
    * By default everyone has a privilege level of 1.
    * By default all chassis have a privilege level of 1.
* `/pl "player"`  
  * `"player"` can be partial or full name.  
* `/pl`  
***
**Examples:**  
* `/pl Mr. 5` will give **Mr. X.** a privilege level of **5**.  
* `/pl Mr. 0` will prevent **Mr. X.** from building any vehicle (by default).
* `/pl Oktay` will display **Oktay**'s privilege level.
* `/pl` will display **your** privilege level.