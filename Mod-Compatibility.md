<!--##########(COMMENT START) (COMMENT START) (COMMENT START) (COMMENT START)############################
* []() **()**
  > Tracked Issues: [#]()    
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)
[`1`|`1`|`1`] `00.0.2021`    

* []() **()**
  > Additional testing is required.  

* []() **()**
  > Feature included in RimThreaded.  
##############(COMMENT END) (COMMENT END) (COMMENT END) (COMMENT END)#################################-->

---

* [Home](https://github.com/cseelhoff/RimThreaded/wiki)
* For Users
  * [Q&A](https://github.com/cseelhoff/RimThreaded/wiki/Q&A)
  * [Features](https://github.com/cseelhoff/RimThreaded/wiki/Features)
  * [Bug Report Guide](https://github.com/cseelhoff/RimThreaded/wiki/Bug-Report-Guide) 
  * [Community Modpack](https://github.com/pastorismylord/Community-Modpack)
    * [Community Modpack Wiki](https://github.com/pastorismylord/Community-Modpack/wiki)
  * [RT Known Issues & Roadmap](https://github.com/cseelhoff/RimThreaded/projects/1?fullscreen=true)  
    * [New Bug Report](https://github.com/cseelhoff/RimThreaded/issues/new/choose)
  * [Mod Compatibility](https://github.com/cseelhoff/RimThreaded/wiki/Mod-Compatibility) <- You Are Here!
    * [Special Cases](https://github.com/cseelhoff/RimThreaded/wiki/Mod-Compatibility/#SCases)
    * [Known Mod Compatibility Issues](https://github.com/cseelhoff/RimThreaded/projects/3?fullscreen=true)

---

* Table of Contents
  * [General Compatibility](#GCompatibility) 
  * [Special Cases](#SCases)
  * [Incompatible Mods](#Incompatible) 
  * [Compatible Mods](#Compatible)    
  <!--* [Previously Incompatible Mods](#PIncompatible) -->

------------------------------------------------------

## Do not harass other modders about RimThreaded compatibility!
## Most compatibility issues need to be solved on our end.

------------------------------------------------------
# General Compatibility <a name="GCompatibility"/>

* You can find all tracked mod incompatibility issues [here.](https://github.com/cseelhoff/RimThreaded/projects/3?fullscreen=true)
* **If a mod is not listed as incompatible, assume that it is compatible.**  
* Mods that alter World tick are not safe to use with RimThreaded.
* XML mods are always safe to use with RimThreaded.   
* **Experimental mods not released on the steam workshop like Zerith Pre-Patcher should be considered incompatible.**  
* Do not use incompatible mods even if there are no tracked issues.
* User votes explained: [`Works Well`|`Minor Issues`|`Game Breaking`] `Last updated` `RimThreaded version`
------------------------------------------------------

# Special Cases <a name="SCases"/>
Some mods require specific settings to work with RimThreaded. Known cases of mods like that will be listed here.

* [Performance Optimizer](https://steamcommunity.com/sharedfiles/filedetails/?id=2664723367) <details> <summary>Settings</summary> 
![Settings P1](https://github.com/Niilo007/RimThreaded-Stuff/blob/main/GitHub%20RT%20Files/Misc/RT%20Performance%20Optimizer%20Settings%201%20V1.png)
![Settings P2](https://github.com/Niilo007/RimThreaded-Stuff/blob/main/GitHub%20RT%20Files/Misc/RT%20Performance%20Optimizer%20Settings%202%20V1.png)
</details>

------------------------------------------------------

#### Not required with RimThreaded (Feature Overlap)
* [No Forced Slowdown](https://steamcommunity.com/sharedfiles/filedetails/?id=1419593453)

* [Smart Speed](https://steamcommunity.com/sharedfiles/filedetails/?id=1504723424)

* [TicksPerSecond](https://steamcommunity.com/sharedfiles/filedetails/?id=2231840984)

> ### [Features included in RimThreaded.](https://github.com/cseelhoff/RimThreaded/wiki/Features) 

------------------------------------------------------

# THIS PAGE IS MOSTLY OUT DATED!
# SEE THE [ISSUES](https://github.com/cseelhoff/RimThreaded/issues) FOR TRACKED COMPATIBILITY ISSUES!

-----------------

# Incompatible* <a name="Incompatible"/>    
#### *See "Tracked Issues" for details!


* Experimental mods not released on the steam workshop like Zerith Pre-Patcher should be considered incompatible. 


#### Alters Tick Method (Method overlap with RimThreaded = harder to make compatible)

* [RocketMan - Performance Boost Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2479389928)
  > 
  > More Info: https://github.com/cseelhoff/RimThreaded/projects/5#card-61447492
  > 
  > Pawn dilation alters pawn tick method, which colides with RimThreaded

* [[D] Time Control](https://steamcommunity.com/sharedfiles/filedetails/?id=2109225757) 
  > 
  > More Info: https://github.com/cseelhoff/RimThreaded/projects/5#card-61447140
  > 
  > Alters the game tick function which is the main function RimThreaded mutithreads, most likely this mod will never be compatible.
  > Prevents caravans from moving. [`???`]

#### *General Mods:

* [Rimworld of Magic](https://steamcommunity.com/sharedfiles/filedetails/?id=1201382956)
  > More Info: https://github.com/cseelhoff/RimThreaded/projects/5#card-61446700
  >
  > Tracked Issues:     
  > It mostly work, [#552](https://github.com/cseelhoff/RimThreaded/issues/552) `Open` Mages from A Rimworld of Magic, when low on Mana and assigned to the Magic job category, with an uncompleted bill on the Magical Forge, will not do any other assigned jobs in any other job categories.
  > [#553](https://github.com/cseelhoff/RimThreaded/issues/553) `Open` Shaman's Lightning Totems from A Rimworld of Magic crash the game. 
  > chaos mage: katon (ninja), chaos mage: ray of hope(light mage), chaos mages can use their chaos tradition spell to get 2 to 5 spells from other classes, these spells have been tested with their original classes, and they work just fine, they just 100% dont work if a chaos mage casts them.

* [Biomes! Islands](https://steamcommunity.com/sharedfiles/filedetails/?id=2038001322)
  > Tracked Issues:    
  > [#256](https://github.com/cseelhoff/RimThreaded/issues/256) `Open`   `18.8.2021` `Confirmed`   
  > [#453](https://github.com/cseelhoff/RimThreaded/issues/453) `Closed`   `18.8.2021` `Confirmed`   
  > Breaks path finding.   

* [Rim of Madness - Vampires](https://steamcommunity.com/sharedfiles/filedetails/?id=1187010034)

* [Doors Expanded (Dev)](https://steamcommunity.com/sharedfiles/filedetails/?id=2195733555)
  > Tracked Issues:     
  > [#550](https://github.com/cseelhoff/RimThreaded/issues/550) `Closed`
  > Large doors drastically alter region calculations, may be incompatible.

* [PawnMorpher](https://steamcommunity.com/sharedfiles/filedetails/?id=1786466855)
  > Tracked Issues:    
  > [563](https://github.com/cseelhoff/RimThreaded/issues/563) `Open`

* [Rimhivers](https://steamcommunity.com/sharedfiles/filedetails/?id=2506643795)
  > Tracked Issues:
  > [566](https://github.com/cseelhoff/RimThreaded/issues/566) `Open`

* [TerrainMovementKit](https://steamcommunity.com/sharedfiles/filedetails/?id=2048567351)
  > Tracked Issues:    
  > [#256](https://github.com/cseelhoff/RimThreaded/issues/256) `Open`  

* [Vanilla Events Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=1938420742)
  > Tracked Issues:
  > [565](https://github.com/cseelhoff/RimThreaded/issues/565) `Closed`
  > Drought event causes errors, random slow downs and autosave issues

* [Turn It On and Off](https://steamcommunity.com/sharedfiles/filedetails/?id=2007163386)
  > Tracked Issues:     
  > [#488](https://github.com/cseelhoff/RimThreaded/issues/488) `Open` `20.4.2021` `Confirmed` `bababooeyy`        

* [Zetrith's Multiplayer mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1752864297) 
  > Suspected incompatible, no real world data to support compatibility.

------------------------------------------------------


# Pending deep testing, suspected compatible:

* [Dreamer's Dream](https://steamcommunity.com/sharedfiles/filedetails/?id=2514986353)
  > Tracked Issues:     
  > Alters ticks from pawn class

* [TD Enhancement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=1339135272) 
  > ~~Steam Users have reported Grammar issues with this mod~~

* [Turn It On and Off - RePowered](https://steamcommunity.com/sharedfiles/filedetails/?id=2228219259)

* [Combat Extended](https://steamcommunity.com/sharedfiles/filedetails/?id=1631756268)
  > Tracked issues: Shotguns and mortar explosions can throw random red errors

* [Call of Cthulhu - Cosmic Horrors](https://steamcommunity.com/sharedfiles/filedetails/?id=765890823)
  > Tracked issues: none

* [Prison Labor](https://steamcommunity.com/workshop/filedetails/?id=1899474310)
  > Tracked Issues: none
  > This mod uses a significant amount of destructive patches on frequently and widely used methods
 
* [Rim War](https://steamcommunity.com/sharedfiles/filedetails/?id=2222935097)
  > Tracked Issues:    
  > [#252](https://github.com/cseelhoff/RimThreaded/issues/252) `Open` `20.4.2021`  
  > Disable Rim War threading to test

* [Semi Random Research](https://steamcommunity.com/sharedfiles/filedetails/?id=2375902187)
  > Tracked Issues:     
  > [#492](https://github.com/cseelhoff/RimThreaded/issues/492) `Open`
  > Random errors may happen

* [Replace Stuff](https://steamcommunity.com/sharedfiles/filedetails/?id=1372003680)
  > Tracked Issues:     
  > Random red errors when geysers tick

* [Project RimFactory Revived](https://steamcommunity.com/sharedfiles/filedetails/?id=2033979700)
  > 1 user reported underground objects not working as intended, we need a knowledgeable tester to deep test it

* [Share The Load](https://steamcommunity.com/sharedfiles/filedetails/?id=1356838246)
  > 1 user reported blueprints not working as intended.

* [Fluffy Breakdowns](https://steamcommunity.com/sharedfiles/filedetails/?id=726244033)  
  > Tracked issues: none 

* [Search and Destroy](https://steamcommunity.com/sharedfiles/filedetails/?id=1467764609) 
  > Tracked issues: none

------------------------------------------------------

# Compatible <a name="Compatible"/>



* Mods not listed as incompatible.
* Previously Incompatible Mods.
* Everything else on the Steam Workshop


------------------------------------------------------
