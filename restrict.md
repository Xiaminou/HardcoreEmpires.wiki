`!restrict` or `/restrict` is a chat command added by [Squadcontrol](https://github.com/Xiaminou/Empires-Server-Config/wiki/Squadcontrol), it allows commanders to restrict chassis to be use alongside [`/pl`](https://github.com/Xiaminou/HardcoreEmpires/wiki/pl).

Syntax: `/restrict "chassis" "privilege level"`  
* `"chassis"` is the name of a chassis.
  * APC
  * LT
  * med
  * arty
  * heavy
  * All  
* `"privilege level"` is any number.
  * By default everyone has a privilege level of 1.
  * By default all chassis have a privilege level of 1.

Examples: 
* `/restrict Arty 5` will restrict [**Artillery**](https://wiki.empiresmod.com/Artillery) to a privilege level of **5**.
* `/restrict all 2` will restrict **all chassis** to a privilege level of **2**.
* `/restrict all 1` will restrict **all chassis** to a privilege level of **1**. It will effectively reset the restriction levels and allow everyone without a privilege level of 0 to build all vehicles.