`create` is a chat command added by [Empfun](https://github.com/Xiaminou/Empires-Server-Config/wiki/Empfun), it allows administrators to create various entities. 
***
**Syntax:**  
* `/create "building" "team"`
  * `"building"`:
    * `rax`: Barracks
    * `armory`: Armory
    * `vf`: Vehicle Factory
    * `radar`: Radar
    * `rs`: Repair Station
    * `ml`: Missile Launcher Turret
    * `mg`: Machine Gun Turret
    * `ref`: Refinery
    * `wall`: Wall
  * `"team"`:
    * `nf`: Northern Faction
    * `be`: Brenodi Empire
* `/create flag "owner" "IsSpawnLocation" "HasEquipment" "resrate" "playersRequired" "bleed" "capTime" "name"`  
  * `"owner"`: The initial owner of the flag. (`0`: Neutral; `nf`: Northern Faction; `be`: Brenodi Empire)
  * `"IsSpawnLocation"`: Does the flag act as a spawn point? (`0`: No; `1`: Yes.)
  * `"HasEquipment"`: Does the flag has Ammo and Health crates? (`0`: No; `1`: Yes.) 
  * `"resrate"`: Resources given by the flag. (in resource/s)
  * `"playersRequired"`: How many players are required to capture the flag.
  * `"bleed"`: How many reinforcements does the flag take from the opposite team. (in tickets/s)
  * `"capTime"`: How long does it take to capture the flag. (in seconds)
  * `"name"`: The name of the flag.
***
**Examples:** 
* `/create rax nf` will create a Northern Faction Barracks where you're aiming.
* `/create ref be` will create a Brenodi Empire Refinery where you're aiming
* `/create flag 0 1 1 2 1 0 10 Flag1` will create a flag neutral flag named Flag1 that's a spawn point with equipment and gives 2 resources.