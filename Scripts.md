Scripts are what determine certain attributes of Empires such as weapons damage, projectile speed, engine cooling, building health etc...  
Hardore Empires modifies a few of these value to better fit its gameplay.  
All scripts changes can be found [on this github](https://github.com/Xiaminou/HardcoreEmpires/tree/master/empires/scripts).
***
**February 27th 2019:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Weapons ([vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts/vehicle_weapons.txt))
    * Bio Machine Gun
      * Changed `Explosion Radius` from `0` to `20`.
      * Changed `Explosion Force` from `0` to `10`.
    * Depleted Uranium Machine Gun
      * Changed `Cycle Time` from `0.1` to `0.121`.
      * Changed `Explosion Radius` from `50` to `10`.
      * Changed `Explosion Force` from `30` to `10`.
    * Depleted Uranium Heavy Machine Gun
      * Changed `Damage` from `8` to `7`.
      * Changed `Heat` from `0.5` to `0.7`.
      * Changed `Cycle Time` from `0.1` to `0.121`.
      * Changed `Explosion Radius` from `50` to `10`.
      * Changed `Explosion Force` from `30` to `10`.
      * Changed `MinimalDamage` from `7` to `6`.
    * Plasma Machine Gun
      * Changed `Damage` from `5` to `10`.
      * Changed `Heat` from `1` to `1.8`.
      * Changed `Explosion Radius` from `10` to `50`.
      * Changed `Explosion Force` from `10` to `30`.
      * Changed `MinimalDamage` from `4` to `8`.
    * Plasma Heavy Machine Gun
      * Changed `Damage` from `6` to `12`.
      * Changed `Heat` from `1.4` to `2`.
      * Changed `Heat to Target` from `2.3` to `3`.
      * Changed `Explosion Radius` from `10` to `50`.
      * Changed `Explosion Force` from `10` to `30`.
      * Changed `MinimalDamage` from `5` to `10`.
    * High-Explosive Machine Gun
      * Changed `Damage` from `10` to `8`.
      * Changed `MinimalDamage` from `9` to `7`.
    * High-Explosive Heavy Machine Gun
      * Changed `Damage` from `13` to `11`.
      * Changed `MinimalDamage` from `11` to `10`.
***
**February 26th 2019:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Surface Properties ([surfaceproperties_empires.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts/surfaceproperties_empires.txt))
    * Snow
      * Changed `friction` from `0.8` to `0.75`.
***
**February 20th 2019:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Armors ([vehicle_armor.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts/vehicle_armor.txt))
    * Plain Armor
      * Changed `Cost` from `5` to `6`.
      * Changed `Health` from `40` to `50`.
  * Vehicle Engines ([vehicle_engines.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts/vehicle_engines.txt))
    * Jeep
      * Standard
        * Changed `Horsepower Health Modifier` from `0.25` to `0.40`.
***
**February 17th 2019:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Infantry Weapons ([Scripts](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts))
    * Implemented Empty's new Particle Effects.
  * SMG2 ([weapon_emp_imp_smg2.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts/weapon_emp_imp_smg2.txt)) ([weapon_emp_nf_smg2.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts/weapon_emp_nf_smg2.txt))
    * Changed `JumpingSpreadIncrement` from `0.1` to `0.01`.
    * Changed `JumpingSpreadDecrement` from `0.5` to `0.05`.
  * NF .50CAL ([weapon_emp_nf_50cal.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts/weapon_emp_nf_50cal.txt))
    * Changed `JumpingSpreadIncrement` from `0.2` to `0.02`.
    * Changed `JumpingSpreadDecrement` from `0.5` to `0.05`.

***
**February 14th 2019:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Jeep Handling ([imp_jeep.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts/imperial/vehicles/ground/jeep/imp_jeep.txt)) ([nf_jeep.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts/nf/vehicles/ground/jeep/nf_jeep.txt))
    * Implemented Reznov new Jeep Handling scripts, with turbo!
***
**February 3rd 2019:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Engines ([vehicle_engines.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_engines.txt))
    * Armored Personnel Carriers
      * 3 Phase Electric
        * Changed `Heat Output At Max` from `3` to `4`.
      * Fission Reactor
        * Changed `Heat Output At Max` from `0` to `-2`.
        * Changed `Heat Output At Idle` from `1` to `2`.
      * Bio Diesel
        * Changed `Heat Output At Max` from `2` to `1`.
    * Light Tanks and Armored Fighting Vehicles
      * 3 Phase Electric
        * Changed `Heat Output At Max` from `3` to `4`.
      * Fission Reactor
        * Changed `Heat Output At Max` from `0` to `-2`.
        * Changed `Heat Output At Idle` from `1` to `2`.
      * Bio Diesel
        * Changed `Heat Output At Max` from `2` to `1`.
    * Medium Tanks
      * 3 Phase Electric
        * Changed `Heat Output At Max` from `3` to `4`.
      * Fission Reactor
        * Changed `Heat Output At Max` from `0` to `-2`.
        * Changed `Heat Output At Idle` from `1` to `2`.
      * Bio Diesel
        * Changed `Heat Output At Max` from `2` to `1`.
    * Heavy Tanks
      * 3 Phase Electric
        * Changed `Heat Output At Max` from `3` to `4`.
      * Fission Reactor
        * Changed `Heat Output At Max` from `0` to `-2`.
        * Changed `Heat Output At Idle` from `1` to `2`.
      * Bio Diesel
        * Changed `Heat Output At Max` from `2` to `1`.
  * Vehicle Weapons ([vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_weapons.txt))
    * Grenade Launcher
      * Changed `Speed` from `800` to `900`.
    * High Explosive Grenade Launcher
      * Changed `Speed` from `900` to `1000`.
      * Changed `Reload Time` from `7` to `6`.
    * High Explosive Machine Gun
      * Changed `Explosion Radius` from `200` to `100`.
      * Changed `Explosion Force` from `100` to `50`.
    * High Explosive Heavy Machine Gun
      * Changed `Explosion Radius` from `200` to `100`.
      * Changed `Explosion Force` from `100` to `50`.
***
**February 3rd 2019:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Weapons ([vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_weapons.txt))
    * High Explosive Heavy Machine Gun
      * Changed `Heat` from `3` to `2.5`.
  * Northern Faction Armored Personnel Carrier ([vehicle_nf_apc.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_nf_apc.txt))
    * Changed `Max Weight` from `799` to `784`.
  * Brenodi Empire Armored Personnel Carrier ([vehicle_imp_apc.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_imp_apc.txt))
    * Changed `Max Weight` from `834` to `819`.
  * Brenodi Empire Assault Rifle ([weapon_emp_imp_rifle1.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/weapon_emp_imp_rifle1.txt))
    * Changed `CycleTime` from `0.095` to `0.105`.
  * Brenodi Empire Heavy Rifle ([weapon_emp_imp_rifle2.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/weapon_emp_imp_rifle2.txt))
    * Changed `CycleTime` from `0.08` to `0.075`.
  * Northern Faction Shot Pistol ([weapon_emp_nf_shot_pistol.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/weapon_emp_nf_shot_pistol.txt))
    * Changed `Damage` from `14` to `15`.
    * Changed `Bullets` from `9` to `7`.
    * Changed `MinimalDamage` from `5` to `6`.
***
**January 14th 2019:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Weapons ([scripts](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts))
    * All Weapons
      * Changed `FalloffEnd` from `X` to `10000`.
  * Vehicle Weapons ([vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_weapons.txt))
    * Bio Machine Gun
      * Changed `Heat` from `1` to `2`.
      * Changed `FalloffStart` from `0` to `5000`.
      * Changed `FalloffEnd` from `8000` to `10000`.
      * Changed `MinimalDamage` from `4` to `6`.
    * Depleted Uranium Machine Gun
      * Changed `Heat` from `0.5` to `0.4`.
      * Changed `FalloffStart` from `0` to `5000`.
      * Changed `FalloffEnd` from `6500` to `10000`.
      * Changed `MinimalDamage` from `3` to `4`.
    * Depleted Uranium Heavy Machine Gun
      * Changed `FalloffStart` from `0` to `5000`.
      * Changed `FalloffEnd` from `6500` to `10000`.
      * Changed `MinimalDamage` from `5` to `7`.
    * Plasma Machine Gun
      * Changed `MinimalDamage` from `3` to `4`.
    * Plasma Heavy Machine Gun
      * Changed `MinimalDamage` from `4` to `5`.
    * High Explosive Machine Gun
      * Changed `MinimalDamage` from `10` to `9`.
    * High Explosive Heavy Machine Gun
      * Changed `MinimalDamage` from `13` to `11`.
***
**November 12th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Research ([research_items.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/research_items.txt))
    * Upgraded_Chassis
      * Changed `Cost` from `480` to `360`.
      * Changed `Time` from `120` to `90`.
    * Advanced_Chassis
      * Changed `Cost` from `800` to `600`.
      * Changed `Time` from `200` to `150`.
    * Heavy_Tank_Chassis
      * Changed `Cost` from `960` to `720`.
      * Changed `Time` from `240` to `180`.

***
**November 12th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Weapons ([vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_weapons.txt))
    * Biological Machine Gun
      * Changed `Player Bio Time` from `1` to `1.1`.
      * Changed `Player Bio Interval` from `0.2` to `0.21`.
      * Changed `Vehicle Bio Time` from `1` to `1.1`.
      * Changed `Vehicle Bio Interval` from `0.2` to `0.21`.
    * Virulent Cannon
      * Changed `Vehicle Bio Time` from `4` to `4.25`.


***
**October 27th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Armors ([vehicle_armor.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_armor.txt))
    * Reflective
      * Changed `Bioweapon Damage Modifier` from `0.85` to `0.75`.
      * Changed `BioArtResist` from `0` to `0.1`.


***
**October 24th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Brenodi Empire APC ([vehicle_imp_apc.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_imp_apc.txt))
    * Changed `Max Weight` from `809` to `834`.
  * Northern Faction APC ([vehicle_nf_apc.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_nf_apc.txt))
    * Changed `Max Weight` from `774` to `799`.

***
**October 17th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Weapons ([vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_weapons.txt))
    * 180mm Artillery Cannon
      * Changed `Damage` from `265` to `100`.
      * Changed `Heat` from `15` to `10`.
      * Changed `Cycle Time` from `2.5` to `2`.
      * Changed `Total Ammo Clips` from `4` to `3`.
      * Changed `Reload Time` from `4.5` to `6`.
      * Changed `Explosion Force` from `6000` to `3000`.
    * 203mm Artillery Cannon
      * Changed `Damage` from `375` to `175`.
      * Changed `Heat` from `25` to `20`.
      * Changed `Cycle Time` from `4.75` to `3`.
      * Changed `Explosion Force` from `7500` to `4000`.
    * High-Explosive Artillery Cannon
      * Changed `Heat` from `15` to `25`.

***
**October 13th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Brenodi Empire's Shotgun ([weapon_emp_imp_shotgun.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/2.15/empires/custom/hardcore%20empires/scripts/weapon_emp_imp_shotgun.txt))
    * Changed `Damage` from `17` to `15`.
    * Changed `Fallofend` from `3250` to `3000`.
    * Changed `MinimalDamage` from `11` to `9`.
  * Northern Faction's Shotgun ([weapon_emp_nf_shotgun.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/2.15/empires/custom/hardcore%20empires/scripts/weapon_emp_nf_shotgun.txt))
    * Changed `Damage` from `17` to `15`.
    * Changed `Fallofend` from `3250` to `3000`.
    * Changed `MinimalDamage` from `11` to `9`.
  * Northern Faction's Shotgun ([weapon_emp_nf_shot_pistol.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/2.15/empires/custom/hardcore%20empires/scripts/weapon_emp_nf_shot_pistol.txt))
    * Changed `Damage` from `16` to `14`.
    * Changed `Fallofend` from `3000` to `2500`.
    * Changed `MinimalDamage` from `9` to `7`.


***
**October 12th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Infantry Resistances ([infantry_resists.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/infantry_resists.txt))
    * Scout
      * Changed `GeneralChemistryResist` from `0` to `0.1`.
    * Grenadier
      * Changed `GeneralChemistryResist` from `0.3` to `0.4`.
    * Engineer
      * Changed `GeneralChemistryResist` from `0` to `0.1`.
  * Buildings ([buildings.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/buildings.txt))
    * Buildings
      * Changed `GeneralChemistryResist` from `0.85` to `0.81`.
    * Turrets
      * Changed `GeneralChemistryResist` from `0.7` to `0.68`.
    * Camera/Radar
      * Changed `GeneralChemistryResist` from `0.25` to `0.625`.
  * Vehicle Weapons ([vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_weapons.txt))
    * Grenade Launcher
      * Changed `Damage Type` from `Explosive` to `GeneralChemistry`.
      * Changed `Weight` from `40` to `30`.
      * Changed `Cycle Time` from `2.5` to `2`.
      * Changed `Explosion Radius` from `250` to `300`.
      * Changed `Reload Time` from `6` to `5`.
    * HE Grenade Launcher
      * Changed `Damage Type` from `Explosive` to `GeneralChemistry`.
      * Changed `Reload Time` from `8` to `7`.
***
**October 9th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Infantry Resistances ([infantry_resists.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/infantry_resists.txt))
    * Scout
      * Changed `APBulletResist` from `0.7` to `0.3`.
      * Changed `BulletExplosiveResist` from `0` to `0.4`.
    * Rifleman
      * Changed `APBulletResist` from `0.7` to `0.3`.
      * Changed `BulletExplosiveResist` from `0.1` to `0.5`.
    * Grenadier
      * Changed `APBulletResist` from `0.7` to `0.3`.
      * Changed `BulletExplosiveResist` from `0.3` to `0.7`.
    * Engineer
      * Changed `APBulletResist` from `0.7` to `0.3`.
      * Changed `BulletExplosiveResist` from `0` to `0.4`.
  * Vehicle Weapons ([vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_weapons.txt))
    * Bio Machine Gun
      * Changed `Projectile Spread` from `0.025` to `0.022`.
      * Changed `Player Bio Damage` from `5` to `2`.
      * Changed `Player Bio Time` from `5` to `1`.
      * Changed `Player Bio Interval` from `1` to `0.2`.
    * Depleted Uranium MG
      * Changed `Projectile Spread` from `0.018` to `0.015`.
    * Depleted Uranium HMG
      * Changed `Projectile Spread` from `0.018` to `0.014`.
    * Plasma MG
      * Changed `Projectile Spread` from `0.02` to `0.015`.
    * High Energy Plasma MG
      * Changed `Projectile Spread` from `0.015` to `0.013`.
    * HE MG
      * Changed `Projectile Spread` from `0.025` to `0.022`.
      * Changed `MinimalDamage` from `8` to `10`.
    * HE HMG
      * Changed `Projectile Spread` from `0.025` to `0.021`.
      * Changed `MinimalDamage` from `10` to `13`.
    * Railgun
      * Changed `Clip Size` from `35` to `50`.
    * Overcharged Railgun
      * Changed `Clip Size` from `35` to `50`.
    * Nuclear Missile
      * Changed `Heat to Target` from `0` to `10.
***
**October 6th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Armors ([vehicle_armor.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_armor.txt))
    * Plain
      * Changed `Damage To Heat Absorbed` from `0.02` to `0.01`.
    * Composite
      * Changed `Damage To Heat Absorbed` from `-0.03` to `-0.04`.
    * Reactive
      * Changed `Damage To Heat Absorbed` from `0.02` to `0.01`.
    * Deflective
      * Changed `Damage To Heat Absorbed` from `0.02` to `0.01`.
    * Regenerative
      * Changed `Damage To Heat Absorbed` from `0.02` to `0.01`.
    * Absorbant
      * Changed `Damage To Heat Absorbed` from `-0.28` to `-0.15`.
    * Capacitive
      * Changed `Damage To Heat Absorbed` from `0.04` to `0.02`.
    * Commander
      * Changed `Damage To Heat Absorbed` from `0.06` to `0.03`.
***
**October 3rd 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Weapons ([vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_weapons.txt))
    * Bio Machine Gun
      * Changed `Vehicle Bio Time` from `2.8` to `1.0`.
  * Vehicle Armors ([vehicle_armor.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_armor.txt))
    * Plain
      * Changed `Angle Modifier` from `0.0` to `0.10`.
      * Changed `Damage To Heat Absorbed` from `0.0` to `0.02`.
    * Composite
      * Changed `Angle Modifier` from `0.25` to `0.35`.
      * Changed `Damage To Heat Absorbed` from `-0.05` to `-0.03`.
    * Reactive
      * Changed `Cost` from `15` to `18`.
      * Changed `Angle Modifier` from `0.0` to `0.10`.
      * Changed `Damage To Heat Absorbed` from `0.0` to `0.02`.
    * Deflective
      * Changed `Angle Modifier` from `0.88` to `1.0`.
      * Changed `Damage To Heat Absorbed` from `0.0` to `0.02`.
    * Regenerative
      * Changed `Angle Modifier` from `0.0` to `0.10`.
      * Changed `Damage To Heat Absorbed` from `0.0` to `0.02`.
    * Absorbant
      * Changed `Angle Modifier` from `0.0` to `0.10`.
      * Changed `Damage To Heat Absorbed` from `-0.3` to `-0.28`.
    * Capacitive
      * Changed `Cost` from `18` to `15`.
      * Changed `Angle Modifier` from `-0.1` to `0.08`.
      * Changed `Damage To Heat Absorbed` from `0.02` to `0.04`.
    * Commander
      * Changed `Angle Modifier` from `0.0` to `0.20`.
      * Changed `Damage To Heat Absorbed` from `0.0` to `0.06`.
***
**October 1st 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Max Ammo ([max_ammo.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/max_ammo.txt))
    * Scout
      * Changed `AMMO_GRENADE` from `2` to `3`.
        * Changes Scout's maximum concussion grenades from 2 to 3.
      * Changed `SPAWN_AMMO_GRENADE` from `2` to `3`.
      * Changed `AMMO_SMG2` from `105` to `140`.
      * Changed `SPAWN_AMMO_SMG2` from `105` to `140`.
      * Changed `AMMO_50CAL` from `60` to `80`.
        * Changes SMG3's maximum ammo from 60 to 80.
      * Changed `SPAWN_AMMO_50CAL` from `60` to `80`.
      * Changed `AMMO_RIFLE` from `15` to `20`.
        * Changes Scout's Sniper Rifle maximum ammo from 15 to 20.
      * Changed `SPAWN_AMMO_RIFLE` from `15` to `20`.
    * Rifleman
      * Changed `AMMO_GRENADE` from `2` to `3`.
        * Changes Rifleman's maximum HE grenades from 2 to 3.
      * Changed `SPAWN_AMMO_GRENADE` from `2` to `3`.
      * Changed `AMMO_SMG2` from `120` to `160`.
        * Changes Rifleman's BE Heavy Rifle maximum ammo from 120 to 160.
      * Changed `SPAWN_AMMO_SMG2` from `120` to `160`.
      * Changed `AMMO_50CAL` from `60` to `80`.
        * Changes SMG3's maximum ammo from 60 to 80.
      * Changed `SPAWN_AMMO_50CAL` from `60` to `80`.
    * Grenadier
      * Changed `AMMO_BUCKSHOT` from `12` to `24`.
        * Changes Grenadier's maximum NF Shot pistol ammo from 12 to 24.
      * Changed `SPAWN_AMMO_BUCKSHOT` from `12` to `24`.
  * Infantry Resistances ([infantry_resists.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/infantry_resists.txt))
    * Rifleman
      * Changed `InfantryBulletResist` from `0.26` to `0.10`.
  * Brenodi Empire's Assault Rifle ([weapon_emp_imp_rifle1.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_imp_rifle1.txt))
    * Changed `Damage` from `28` to `25`.
    * Changed `AccuracyUpgradeModifier` from `0.90` to `0.85`.
  * Brenodi Empire's Heavy Rifle ([weapon_emp_imp_rifle2.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_imp_rifle2.txt))
    * Changed `AccuracyUpgradeModifier` from `0.90` to `0.85`.
  * Northern Faction's Assault Rifle ([weapon_emp_nf_rifle.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_nf_rifle.txt))
    * Changed `FalloffEnd` from `6500` to `6000`.
    * Changed `DuckingSpread` from `0.005` to `0.0045`.
    * Changed `ProneSpread` from `0.004` to `0.0035`.
    * Changed `StandingSpreadModifier` from `0.01` to `0.015`.
  * Northern Faction's Shot Pistol ([weapon_emp_nf_shot_pistol.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_nf_shot_pistol.txt))
    * Changed `Damage` from `11` to `16`.
    * Changed `CycleTime` from `0.5` to `0.6`.
    * Changed `MinimalDamage` from `8` to `9`.
  * Northern Faction's Shotgun ([weapon_emp_nf_shotgun.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_nf_shotgun.txt))
    * Changed `Damage` from `12` to `17`.
    * Changed `MinimalDamage` from `9` to `11`.
  * Brenodi Empire's Shotgun ([weapon_emp_imp_shotgun.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_imp_shotgun.txt))
    * Changed `Damage` from `12` to `17`.
    * Changed `MinimalDamage` from `9` to `11`.
***
**September 29th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Engines ([vehicle_engines.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_engines.txt))
    * All Chassis
      * Standard Engine
        * Changed `Horsepower Health Modifier` from `0` to `0.25`.
      * Gas Turbine
        * Changed `Horsepower Health Modifier` from `0.25` to `0`.
      * 3 Phase Electric
        * Changed `Horsepower Health Modifier` from `0` to `0.5`.
      * Fission Reactor
        * Changed `Horsepower Health Modifier` from `0` to `0.25`.
      * Bio Diesel
        * Changed `Horsepower Health Modifier` from `0` to `0.25`.
      * Advanced Coolant Based
        * Changed `Horsepower Health Modifier` from `0` to `0.25`.
***
**September 27th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Carcass Recycling
    * Artillery Tank ([vehicle_imp_arty_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_imp_arty_tank.txt))
      * Changed `Recycling Max CarcassHealth` from `200` to `175`
    * Heavy Tank ([vehicle_imp_heavy_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_imp_heavy_tank.txt))
      * Changed `Recycling Max CarcassHealth` from `240` to `200`
    * Medium Tank ([vehicle_imp_med_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_imp_med_tank.txt))
      * Changed `Recycling Max CarcassHealth` from `160` to `150`
    * Artillery Tank ([vehicle_nf_arty_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_nf_arty_tank.txt))
      * Changed `Recycling Max CarcassHealth` from `200` to `175`
    * Heavy Tank ([vehicle_nf_heavy_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_nf_heavy_tank.txt))
      * Changed `Recycling Max CarcassHealth` from `240` to `200`
    * Medium Tank ([vehicle_nf_med_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_nf_med_tank.txt))
      * Changed `Recycling Max CarcassHealth` from `160` to `150`
  * Vehicle Engines ([vehicle_engines.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_engines.txt))
    * APC
      * Standard Engine
        * Changed `Cost` from `20` to `10`.
        * Changed `Horsepower` from `700` to `1000`.
      * Gas Turbine
        * Changed `Horsepower` from `1050` to `1250`.
        * Changed `Heat Output At Idle` from `1` to `2`.
        * Changed `Heat Dissipation` from `7` to `8`.
      * 3 Phase Electric
        * Changed `Horsepower` from `1050` to `1250`.
        * Changed `Heat Output At Idle` from `2` to `1`.
        * Changed `Heat Dissipation` from `8` to `7`.
      * Fission Reactor
        * Changed `Horsepower` from `910` to `1150`.
        * Changed `Heat Output At Max` from `-1` to `0`.
        * Changed `Heat Dissipation` from `5` to `6`.
      * Bio Diesel
        * Changed `Horsepower` from `840` to `1100`.
        * Changed `Heat Output At Idle` from `1` to `2`.
        * Changed `Heat Dissipation` from `6` to `7`.
      * Advanced Coolant Based
        * Changed `Horsepower` from `1190` to `1350`.
        * Changed `Heat Output At Max` from `6` to `7`.
    * Light Tank / AFV
      * Standard Engine
        * Changed `Cost` from `30` to `20`.
      * Gas Turbine
        * Changed `Cost` from `20` to `30`.
        * Changed `Heat Output At Idle` from `1` to `2`.
        * Changed `Heat Dissipation` from `7` to `8`.
      * 3 Phase Electric
        * Changed `Cost` from `30` to `40`.
        * Changed `Heat Output At Idle` from `2` to `1`.
        * Changed `Heat Dissipation` from `8` to `7`.
      * Fission Reactor
        * Changed `Cost` from `10` to `30`.
        * Changed `Heat Output At Max` from `-1` to `0`.
        * Changed `Heat Dissipation` from `5` to `6`.
      * Bio Diesel
        * Changed `Cost` from `20` to `25`.
        * Changed `Heat Output At Idle` from `1` to `2`.
        * Changed `Heat Dissipation` from `6` to `7`.
      * Advanced Coolant Based
        * Changed `Cost` from `30` to `40`.
    * Medium Tank
      * Gas Turbine
        * Changed `Cost` from `20` to `40`.
        * Changed `Heat Output At Idle` from `1` to `2`.
        * Changed `Heat Dissipation` from `8` to `9`.
      * 3 Phase Electric
        * Changed `Cost` from `30` to `50`.
        * Changed `Heat Output At Idle` from `2` to `1`.
        * Changed `Heat Dissipation` from `9` to `8`.
      * Fission Reactor
        * Changed `Cost` from `10` to `40`.
        * Changed `Heat Output At Max` from `-1` to `0`.
        * Changed `Heat Dissipation` from `6` to `7`.
      * Bio Diesel
        * Changed `Cost` from `20` to `35`.
        * Changed `Heat Output At Idle` from `1` to `2`.
        * Changed `Heat Dissipation` from `7` to `8`.
      * Advanced Coolant Based
        * Changed `Cost` from `30` to `50`.
    * Heavy Tank
      * Standard Engine
        * Changed `Cost` from `30` to `40`.
      * Gas Turbine
        * Changed `Cost` from `20` to `60`.
        * Changed `Heat Output At Idle` from `1` to `2`.
        * Changed `Heat Dissipation` from `9` to `10`.
      * 3 Phase Electric
        * Changed `Cost` from `30` to `80`.
        * Changed `Heat Output At Idle` from `2` to `1`.
        * Changed `Heat Dissipation` from `10` to `9`.
      * Fission Reactor
        * Changed `Cost` from `10` to `60`.
        * Changed `Heat Output At Max` from `-1` to `0`.
        * Changed `Heat Dissipation` from `7` to `8`.
      * Bio Diesel
        * Changed `Cost` from `20` to `50`.
        * Changed `Heat Output At Idle` from `1` to `2`.
        * Changed `Heat Dissipation` from `8` to `9`.
      * Advanced Coolant Based
        * Changed `Cost` from `30` to `80`.
    * Artillery
      * Standard Engine
        * Changed `Cost` from `30` to `40`.
        * Changed `Heat Dissipation` from `5` to `6`.
      * Gas Turbine
        * Changed `Cost` from `20` to `60`.
        * Changed `Heat Output At Idle` from `1` to `2`.
        * Changed `Heat Dissipation` from `8` to `9`.
      * 3 Phase Electric
        * Changed `Cost` from `40` to `80`.
        * Changed `Heat Output At Idle` from `2` to `1`.
        * Changed `Heat Dissipation` from `9` to `8`.
      * Fission Reactor
        * Changed `Cost` from `10` to `60`.
      * Bio Diesel
        * Changed `Cost` from `20` to `50`.
        * Changed `Heat Output At Idle` from `1` to `2`.
        * Changed `Heat Dissipation` from `7` to `8`.
      * Advanced Coolant Based
        * Changed `Cost` from `30` to `80`.
        * Changed `Heat Output At Max` from `8` to `5`.

***

**September 5th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Brenodi Empire's Assault Rifle ([weapon_emp_imp_rifle1.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_imp_rifle1.txt))
    * Changed `Damage` from `28` to `26`.
    * Changed `CycleTime` from `0.090` to `0.095`.
    * Changed `MinimalDamage` from `22` to `19`.
    * Changed `DuckingSpread` from `0.003` to `0.004`.
    * Changed `ProneSpread` from `0.002` to `0.003`.
  * Brenodi Empire's Heavy Rifle ([weapon_emp_imp_rifle2.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_imp_rifle2.txt))
    * Changed `Damage` from `21` to `23`.
    * Changed `MinimalDamage` from `16` to `17`.
    * Changed `ProneSpread` from `0.002` to `0.004`.
  * Northern Faction's Assault Rifle ([weapon_emp_nf_rifle.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_nf_rifle.txt))
    * Changed `Falloff` from `3000` to `3500`.
  * Brenodi Empire's Pistol 1 ([weapon_emp_imp_pistol1.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_imp_pistol1.txt))
    * Changed `MeleeDamage` from `70` to `40`.
    * Changed `MeleeCycleTime` from `0.5` to `0.4`.
  * Northern Faction's Pistol ([weapon_emp_nf_pistol.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_nf_pistol.txt))
    * Changed `MeleeDamage` from `70` to `40`.
    * Changed `MeleeCycleTime` from `0.5` to `0.4`.
  * Brenodi Empire's SMG 1 ([weapon_emp_imp_smg1.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_imp_smg1.txt))
    * Changed `MeleeCycleTime` from `0.5` to `0.55`.
  * Brenodi Empire's SMG 2 ([weapon_emp_imp_smg2.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_imp_smg2.txt))
    * Changed `MeleeCycleTime` from `0.5` to `0.55`.
  * Northern Faction's SMG 1 ([weapon_emp_nf_smg1.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_nf_smg1.txt))
    * Changed `MeleeCycleTime` from `0.5` to `0.55`.
  * Northern Faction's SMG 2 ([weapon_emp_nf_smg2.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_nf_smg2.txt))
    * Changed `MeleeCycleTime` from `0.5` to `0.55`.
  * Vehicle Weapons ([vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_weapons.txt))
    * Guided ML
      * Changed `Damage` from `70` to `66`.
    * TOW Guided ML
      * Changed `Damage` from `75` to `70`.
    * Homing ML
      * Changed `Cycle Time` from `1.0` to `1.1`.
      * Changed `Lock On Time` from `0.55` to `0.4`.
    * Improved Homing ML
      * Changed `Cycle Time` from `1.0` to `1.1`.

***

**July 7th 2018:**
* [vehicle_armor.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_armor.txt)
  * Deflective
    * Changed `Cost` from `18` to `16`.
  * Regenerative
    * Changed `Cost` from `15` to `12`.
  * Absorbant
    * Changed `Cost` from `4` to `8`.
  * Composite
    * Changed `Cost` from `20` to `18`.
* [vehicle_weapons.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/vehicle_weapons.txt)
  * Standard ML
    * Changed `Speed` from `1600` to `2300`.
  * Upgraded ML
    * Changed `Speed` from `2500` to `2800`.
  * Heavy-Duty ML
    * Changed `Speed` from `2650` to `3000`.
  * Biological Warhead
    * Changed `Speed` from `1800` to `2400`.
  * Virulent Warhead
    * Changed `Speed` from `1850` to `2500`.
  * Nuclear Missile
    * Changed `Speed` from `1000` to `1100`.
  * Salvo ML
    * Changed `Speed` from `1800` to `2100`.
  * Advanced Salvo ML
    * Changed `Speed` from `1800` to `2200`.
  * Guided ML
    * Changed `Speed` from `1400` to `2000`.
  * TOW Guided ML
    * Changed `Speed` from `1550` to `2100`.
  * Salvo Homing ML
    * Changed `Speed` from `1400` to `2300`.
* [weapon_emp_imp_rpg.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_imp_rpg.txt)
  * Changed `Velocity` from `1800` to `2000`.
* [weapon_emp_nf_rpg.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/scripts/weapon_emp_nf_rpg.txt)
  * Changed `Velocity` from `1800` to `2000`.

***

**June 8th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Buildings ([weapon_emp_imp_rpg.txt](https://github.com/Xiaminou/master/empires/scripts/weapon_emp_imp_rpg.txt))
    * Missile Launcher Turrets
      * Changed `turret missile speed` from `2500` to `2300`.

***

**May 15th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Brenodi Empires RPG ([weapon_emp_imp_rpg.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/weapon_emp_imp_rpg.txt))
    * Changed `Velocity` from `1500` to `1800`.
  * Nortern Faction RPG ([weapon_emp_nf_rpg.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/weapon_emp_nf_rpg.txt))
    * Changed `Velocity` from `1500` to `1800`.

***
**February 9th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Research ([research_items.txt](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts/research_items.txt))
    * Implemented Research Cost, `Cost` = `Time` * 4.
***

**January 17th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Vehicle Engines ([vehicle_engines.txt](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts/vehicle_engines.txt))
    * Artillery Tank
      * Fission Reactor
        * Changed `Max Reverse Speed` from `23` to `24`.
***
**January 11th 2018:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Infantry Weapons ([Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts))
    * Changed `Damage Left Arm Modifier` from `0.7` to `0.9`.
    * Changed `Damage Right Arm Modifier` from `0.7` to `0.9`.
    * Changed `Damage Left Leg Modifier` from `0.7` to `0.8`.
    * Changed `Damage Right Leg Modifier` from `0.7` to `0.8`.
  * Buildings ([buildings.txt](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts/buildings.txt))
    * Missile Launcher Turrets
      * Changed `turret missile speed` from `1100` to `2500`.
***
**September 3rd 2017:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Infantry Weapons ([Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts))
    * Changed `Damage Head Modifier` from `X` to `3`.
  * Max Ammo ([max_ammo.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/max_ammo.txt))
    * Scout
      * Changed `AMMO_RIFLE` from `40` to `15`.
      * Changed `AMMO_50CAL` from `40` to `15`.
  * Brenodi Empire Armored Fighting Vehicle ([vehicle_imp_afv.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_imp_afv.txt))
    * Changed `Recycling Max CarcassHealth` from `120` to `100`.
  * Brenodi Empire Armored Personnel Carrier ([vehicle_imp_apc.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_imp_apc.txt))
    * Changed `Recycling Max CarcassHealth` from `100` to `80`.
  * Brenodi Empire Artillery Tank([vehicle_imp_arty_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_imp_arty_tank.txt))
    * Changed `Recycling Max CarcassHealth` from `240` to `200`.
    * Changed `Friendly Recycling Percentage` from `0.5` to `0.4`.
    * Changed `Enemy Recycling Percentage` from `0.5` to `0.4`.
  * Brenodi Empire Heavy Tank ([vehicle_imp_heavy_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_imp_heavy_tank.txt))
    * Changed `Friendly Recycling Percentage` from `0.5` to `0.4`.
    * Changed `Enemy Recycling Percentage` from `0.5` to `0.4`.
  * Brenodi Empire Jeep ([vehicle_imp_jeep.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_imp_jeep.txt))
    * Changed `Recycling Max CarcassHealth` from `40` to `30`.
    * Changed `Friendly Recycling Percentage` from `0.5` to `0.6`.
    * Changed `Enemy Recycling Percentage` from `0.5` to `0.6`.
  * Brenodi Empire Medium Tank ([vehicle_imp_med_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_imp_med_tank.txt))
    * Changed `Recycling Max CarcassHealth` from `180` to `160`.
  * Northern Faction Armored Fighting Vehicle ([vehicle_nf_light_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_nf_light_tank.txt))
    * Changed `Recycling Max CarcassHealth` from `120` to `100`.
  * Northern Faction Armored Personnel Carrier ([vehicle_nf_apc.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_nf_apc.txt))
    * Changed `Recycling Max CarcassHealth` from `100` to `80`.
  * Northern Faction Artillery Tank([vehicle_nf_arty_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_nf_arty_tank.txt))
    * Changed `Recycling Max CarcassHealth` from `240` to `200`.
    * Changed `Friendly Recycling Percentage` from `0.5` to `0.4`.
    * Changed `Enemy Recycling Percentage` from `0.5` to `0.4`.
  * Northern Faction Heavy Tank ([vehicle_nf_heavy_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_nf_heavy_tank.txt))
    * Changed `Friendly Recycling Percentage` from `0.5` to `0.4`.
    * Changed `Enemy Recycling Percentage` from `0.5` to `0.4`.
  * Northern Faction Jeep ([vehicle_nf_jeep.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_nf_jeep.txt))
    * Changed `Recycling Max CarcassHealth` from `40` to `30`.
    * Changed `Friendly Recycling Percentage` from `0.5` to `0.6`.
    * Changed `Enemy Recycling Percentage` from `0.5` to `0.6`.
  * Northern Faction Medium Tank ([vehicle_nf_med_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_nf_med_tank.txt))
    * Changed `Recycling Max CarcassHealth` from `180` to `160`.
  * Vehicle Weapons ([vehicle_nf_med_tank.txt](https://github.com/Xiaminou/HardcoreEmpires/master/empires/scripts/vehicle_nf_med_tank.txt))
    * Guided Missile Launcher
      * Changed `Recycling Max Total Ammo Clips` from `6` to `8`.
    * TOW Guided Missile Launcher
      * Changed `Recycling Max Total Ammo Clips` from `6` to `8`.

***
**May 18th 2017:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Brenodi Empire Heavy Machine Gun ([weapon_emp_imp_hmg.txt](https://github.com/Xiaminou/HardcoreEmpires/tree/master/empires/custom/hardcore%20empires/scripts/scripts/weapon_emp_imp_hmg.txt))
    * Changed `Damage Head Modifier` from `2` to `2.2`.
  * Brenodi Empire Machine Pistol ([weapon_emp_imp_machinepistol.txt](https://github.com/Xiaminou/HardcoreEmpires/tree/master/empires/custom/hardcore%20empires/scripts/weapon_emp_imp_machinepistol.txt))
    * Changed `Damage Head Modifier` from `2` to `1.9`.
  * Brenodi Empire Pistol ([weapon_emp_imp_pistol1.txt](https://github.com/Xiaminou/HardcoreEmpires/tree/master/empires/custom/hardcore%20empires/scripts/weapon_emp_imp_pistol1.txt))
    * Changed `Damage Head Modifier` from `1.3` to `1.9`.
  * Brenodi Empire Pistol 2([weapon_emp_imp_pistol2.txt](https://github.com/Xiaminou/HardcoreEmpires/tree/master/empires/custom/hardcore%20empires/scripts/weapon_emp_imp_pistol2.txt))
    * Changed `Damage Head Modifier` from `1.5` to `2.1`.  
[...]
***
**May 16th 2017:**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Research ([research_items.txt](https://github.com/Xiaminou/HardcoreEmpires/tree/master/empires/custom/hardcore%20empires/scripts/research_items.txt))
    * Enhanced Grenadier Missiles
      * Changed `Time` from `45` to `1`.
      * Changed `Damage_Modifier` from `30` to `0`.
    * APCR Grenadier Missiles
      * Changed `Time` from `45` to `1`.
      * Changed `Damage_Modifier` from `30` to `0`.

***

**Pre-Github**
* [Scripts](https://github.com/Xiaminou/HardcoreEmpires/wiki/Scripts)
  * Wages ([rankpoints.txt](https://github.com/Xiaminou/HardcoreEmpires/blob/master/empires/custom/hardcore%20empires/scripts/rankpoints.txt))
    * heal
      * Changed `wages` from `20` to `0`.
    * repair
      * Changed `wages` from `20` to `0`.
    * recycle
      * Changed `wages` from `20` to `0`.
    * enemykilled
      * Changed `wages` from `20` to `0`.
    * buildingdestroyed
      * Changed `wages` from `20` to `0`.
    * spottedbuildingdestroyed
      * Changed `wages` from `20` to `0`.
    * sabotage
      * Changed `wages` from `20` to `0`.
    * defuse
      * Changed `wages` from `20` to `0`.
    * capturingflag
      * Changed `wages` from `20` to `0`.
    * criticalassist
      * Changed `wages` from `20` to `0`.
    * simpleassist
      * Changed `wages` from `20` to `0`.
    * tankdestroyed
      * Changed `wages` from `20` to `0`.
    * infantrydestroyedtank
      * Changed `wages` from `20` to `0`.
    * spottedtankdestroyed
      * Changed `wages` from `20` to `0`.
    * commanderbonus
      * Changed `wages` from `20` to `0`.
    * squadleaderbonus
      * Changed `wages` from `20` to `0`.
    * squadbonus
      * Changed `wages` from `20` to `0`.
    * revive
      * Changed `wages` from `20` to `0`.
