`!restrict` or `/restrict` is a chat command added by [Squadcontrol](https://github.com/Xiaminou/Empires-Server-Config/wiki/Squadcontrol), it allows commanders to restrict chassis to be use alongside [`/pl`](https://github.com/Xiaminou/HardcoreEmpires/wiki/pl).

Notes:
* As long as you are the acting Commander you will ignore privilege level restrictions. You can leave the Command Vehicle to build a vehicle in the Vehicle Factory as long as no one else enters the Command Vehicle.
* If someone else enters the Command Vehicle and becomes Commander the chassis restrictions will be reset.
* Restrictions are not saved. If someone else becomes acting Commander and you then become acting Commander again your will have to re-apply the restrictions.

Syntax: `/restrict "chassis" "privilege level"`  
* `"chassis"` is the name of a chassis.
  * `APC` for the [Armored Personnel Carrier](https://wiki.empiresmod.com/APC).
  * `LT` for both the [Brenodi Empires' AFV](https://wiki.empiresmod.com/AFV) and the [Northern Faction's Light Tank](https://wiki.empiresmod.com/Light_Tank).
  * `med` for both the [Brenodi Empires' Imperial Tank](https://wiki.empiresmod.com/Imperial_Tank) and the [Northern Faction's Medium Tank](https://wiki.empiresmod.com/Medium_Tank).
  * `arty` for the [Artillery](https://wiki.empiresmod.com/Artillery).
  * `heavy` for both the [Brenodi Empires' Imperial Heavy Tank](https://wiki.empiresmod.com/Imperial_Heavy_Tank) and the [Northern Faction's Heavy Tank](https://wiki.empiresmod.com/Northern_Heavy_Tank).
  * `All`  for [all vehicles](https://wiki.empiresmod.com/Vehicles).
* `"privilege level"` is any number.
  * By default everyone has a privilege level of 1.
  * By default all chassis have a privilege level of 1.

Examples: 
* `/restrict Arty 5` will restrict [**Artillery**](https://wiki.empiresmod.com/Artillery) to a privilege level of **5**.
* `/restrict all 2` will restrict **all chassis** to a privilege level of **2**.
* `/restrict all 1` will restrict **all chassis** to a privilege level of **1**. It will effectively reset the restriction levels and allow everyone without a privilege level of 0 to build all vehicles.