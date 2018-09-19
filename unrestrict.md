`unrestrict` is a chat command added by [Squadcontrol](https://github.com/Xiaminou/Empires-Server-Config/wiki/Squadcontrol), it allows commanders reset a chassis restriction to its default level of 1.
***
**Notes:**
* As long as you are the acting Commander you will ignore chassis restrictions. You can leave the Command Vehicle to build a vehicle as long as no one else enters the Command Vehicle.
* Privilege levels and chassis restrictions are not reset when the acting Commander changes.
* To change a player's privilege level use [`pl`](https://github.com/Xiaminou/HardcoreEmpires/wiki/pl).
* To change chassis restrictions use [`restrict`](https://github.com/Xiaminou/HardcoreEmpires/wiki/restrict).
* To view the current restriction levels use [`restrictions`](https://github.com/Xiaminou/HardcoreEmpires/wiki/restrictions).
* To reset all privilege and restriction levels use [`rr`](https://github.com/Xiaminou/HardcoreEmpires/wiki/rr).
***
**Syntax:** 
* `/unrestrict "chassis"`  
  * `"chassis"` is the name of a chassis.
    * `APC` for the [Armored Personnel Carrier](https://wiki.empiresmod.com/APC).
    * `LT` for both the [Brenodi Empire's AFV](https://wiki.empiresmod.com/AFV) and the [Northern Faction's Light Tank](https://wiki.empiresmod.com/Light_Tank).
    * `med` for both the [Brenodi Empire's Imperial Tank](https://wiki.empiresmod.com/Imperial_Tank) and the [Northern Faction's Medium Tank](https://wiki.empiresmod.com/Medium_Tank).
    * `arty` for the [Artillery](https://wiki.empiresmod.com/Artillery).
    * `heavy` for both the [Brenodi Empire's Imperial Heavy Tank](https://wiki.empiresmod.com/Imperial_Heavy_Tank) and the [Northern Faction's Heavy Tank](https://wiki.empiresmod.com/Northern_Heavy_Tank).
    * `All`  for [all vehicles](https://wiki.empiresmod.com/Vehicles).
***
**Examples:**  
* `/unrestrict Arty` will reset [**Artillery**](https://wiki.empiresmod.com/Artillery) to a privilege level of **1**.
* `/unrestrict all` will reset **all chassis** to a privilege level of **1**.