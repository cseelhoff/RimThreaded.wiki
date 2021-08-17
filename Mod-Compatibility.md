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

* For Users
  * [Q&A](https://github.com/cseelhoff/RimThreaded/wiki/Q&A)
  * [Features](https://github.com/cseelhoff/RimThreaded/wiki/Features)
  * [Community Modpack](https://github.com/pastorismylord/Community-Modpack)
    * [Community Modpack Wiki](https://github.com/pastorismylord/Community-Modpack/wiki)
  * [RT Known Issues & Roadmap](https://github.com/cseelhoff/RimThreaded/projects/1?fullscreen=true)  
    * [New Bug Report](https://github.com/cseelhoff/RimThreaded/issues/new/choose)
  * [Mod Compatibility](https://github.com/cseelhoff/RimThreaded/wiki/Mod-Compatibility)
    * [Known Mod Compatibility Issues](https://github.com/cseelhoff/RimThreaded/projects/3?fullscreen=true)

---

* Table of Contents
  * [General Compatibility](#GCompatibility)  
  * [Incompatible Mods](#Incompatible) 
  * [Compatible Mods](#Compatible)    
  * [Previously Incompatible Mods](#PIncompatible) 

------------------------------------------------------

# **Attention! this page tracks compatibility for RimThreaded 2.X**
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

#### Not required with RimThreaded (Feature Overlap)
* [No Forced Slowdown](https://steamcommunity.com/sharedfiles/filedetails/?id=1419593453)

* [Smart Speed](https://steamcommunity.com/sharedfiles/filedetails/?id=1504723424)

* [TicksPerSecond](https://steamcommunity.com/sharedfiles/filedetails/?id=2231840984)

> ### [Features included in RimThreaded.](https://github.com/cseelhoff/RimThreaded/wiki/Features) 

------------------------------------------------------
# Incompatible* <a name="Incompatible"/>    
#### *See "Tracked Issues" for details!


* Experimental mods not released on the steam workshop like Zerith Pre-Patcher should be considered incompatible. 


#### Alters Tick Method (Method overlap with RimThreaded = harder to make compatible)

* [RocketMan - Performance Boost Mod](https://steamcommunity.com/sharedfiles/filedetails/?id=2479389928)
  > Pawn dilation alters pawn tick method, which colides with RimThreaded

* [[D] Time Control](https://steamcommunity.com/sharedfiles/filedetails/?id=2109225757) 
  > Alters the game tick function which is the main function RimThreaded mutithreads, most likely this mod will never be compatible.
  > Prevents caravans from moving. [`???`]

* [Dreamer's Dream](https://steamcommunity.com/sharedfiles/filedetails/?id=2514986353)
  > Tracked Issues:     
  > Alters ticks from pawn class

#### *General Mods:

* [Biomes! Islands](https://steamcommunity.com/sharedfiles/filedetails/?id=2038001322)
  > Tracked Issues:    
  > [#256](https://github.com/cseelhoff/RimThreaded/issues/256) `Open`   `18.8.2021` `Confirmed`   
  > [#453](https://github.com/cseelhoff/RimThreaded/issues/453) `Closed`   `18.8.2021` `Confirmed`   

  > Breaks path finding.   

* [Doors Expanded (Dev)](https://steamcommunity.com/sharedfiles/filedetails/?id=2195733555)
  > Tracked Issues:     
  > [#550](https://github.com/cseelhoff/RimThreaded/issues/550) `Closed`
  > Large doors drastically alter region calculations, may be incompatible.

* [PawnMorpher](https://steamcommunity.com/sharedfiles/filedetails/?id=1786466855)
  > Tracked Issues:    
  > [563](https://github.com/cseelhoff/RimThreaded/issues/563) `Open`

* [Prisoner Arena (Continued)](https://steamcommunity.com/sharedfiles/filedetails/?id=2022581505) 
  > Tracked Issues:    
  > [#433](https://github.com/cseelhoff/RimThreaded/issues/433) `Closed`      
  > Causes a crash. (Should be fixed now)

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

* [TD Enhancement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=1339135272) 
  > Steam Users have reported Grammar issues with this mod

* [Turn It On and Off](https://steamcommunity.com/sharedfiles/filedetails/?id=2007163386)
  > Tracked Issues:     
  > [#488](https://github.com/cseelhoff/RimThreaded/issues/488) `Open` `20.4.2021` `Confirmed` `bababooeyy`        

* [Turn It On and Off - RePowered](https://steamcommunity.com/sharedfiles/filedetails/?id=2228219259)

* [Zetrith's Multiplayer mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1752864297) 
  > Suspected incompatible, no real world data to support compatibility.

------------------------------------------------------


# Pending deep testing, suspected compatible:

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

* [Rimworld of Magic](https://steamcommunity.com/sharedfiles/filedetails/?id=1201382956)
  > Tracked Issues:     
  > It mostly work, [#552](https://github.com/cseelhoff/RimThreaded/issues/552) `Open` Mages from A Rimworld of Magic, when low on Mana and assigned to the Magic job category, with an uncompleted bill on the Magical Forge, will not do any other assigned jobs in any other job categories.
  > [#553](https://github.com/cseelhoff/RimThreaded/issues/553) `Open` Shaman's Lightning Totems from A Rimworld of Magic crash the game. 
  > chaos mage: katon (ninja), chaos mage: ray of hope(light mage), chaos mages can use their chaos tradition spell to get 2 to 5 spells from other classes, these spells have been tested with their original classes, and they work just fine, they just 100% dont work if a chaos mage casts them.

* [Project RimFactory Revived](https://steamcommunity.com/sharedfiles/filedetails/?id=2033979700)
  > 1 user reported underground objects not working as intended, we need a knowledgeable tester to deep test it

* [Share The Load](https://steamcommunity.com/sharedfiles/filedetails/?id=1356838246)
  > 1 user reported blueprints not working as intended.

* [Rim of Madness - Vampires](https://steamcommunity.com/sharedfiles/filedetails/?id=1187010034)
  > Tracked issues: none

* [Fluffy Breakdowns](https://steamcommunity.com/sharedfiles/filedetails/?id=726244033)  
  > Tracked issues: none 

* [Search and Destroy](https://steamcommunity.com/sharedfiles/filedetails/?id=1467764609) 
  > Tracked issues: none

------------------------------------------------------

# Compatible <a name="Compatible"/>



* Mods not listed as incompatible.
* Previously Incompatible Mods.


------------------------------------------------------

# Previously Incompatible <a name="PIncompatible"/>

#### **2.3.7**

* [Save Our Ship 2](https://steamcommunity.com/sharedfiles/filedetails/?id=1909914131)
  > Set the thread timeout to 60 seconds (60000) BEFORE  going to space

* [Field Medic [1.0+]](https://steamcommunity.com/sharedfiles/filedetails/?id=1541287769)


#### **2.3.3**

* [Best Mix (Continued)](https://steamcommunity.com/sharedfiles/filedetails/?id=2195986094)

* [Kijin Race 2.0](https://steamcommunity.com/sharedfiles/filedetails/?id=1918120749) **(Issue with the hot spring.)**
 
* [Standalone Hot Spring [BAL]](https://steamcommunity.com/sharedfiles/filedetails/?id=2205980094)  
  

#### **2.2.19**


* [Zombieland](https://steamcommunity.com/sharedfiles/filedetails/?id=928376710)

* [[WH40k]Adeptus Mechanicus: Magos Xenobiologis](https://steamcommunity.com/sharedfiles/filedetails/?id=1541499916)
 
* [Empire](https://steamcommunity.com/sharedfiles/filedetails/?id=2006535182)    

* [Allow Dead Animals](https://steamcommunity.com/sharedfiles/filedetails/?id=2403873031)  


* [Better Pawn Control](https://steamcommunity.com/sharedfiles/filedetails/?id=1541460369) 

* [Psychology (unofficial 1.1/1.2)](https://steamcommunity.com/sharedfiles/filedetails/?id=2016263135)
 
* RJW
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)    
      
* [Trader ships](https://steamcommunity.com/sharedfiles/filedetails/?id=2046222331)  
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)   
  
* [Vanilla Achievements Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2288125657)  

* [Vanilla Social Interactions Expanded](https://steamcommunity.com/sharedfiles/filedetails/?id=2439736083)  
 

2.2.17

* [Lighter Than Fast](https://steamcommunity.com/sharedfiles/filedetails/?id=1240656304) 

* [Grab Your Tool!](https://steamcommunity.com/sharedfiles/filedetails/?id=2355912467)
  
* [Labels on Floor](https://steamcommunity.com/sharedfiles/filedetails/?id=1408863965)   
     
* [Locks 2: Lock Them Out!](https://steamcommunity.com/sharedfiles/filedetails/?id=2285862824)   

* [Where is my weapon?](https://steamcommunity.com/sharedfiles/filedetails/?id=1539028008) 

* [DontBlockDoor[1.0-1.2]](https://steamcommunity.com/sharedfiles/filedetails/?id=1691076769) 

* [Crash Landing](https://steamcommunity.com/sharedfiles/filedetails/?id=730384702)

2.2.8


* [Android tiers](https://steamcommunity.com/sharedfiles/filedetails/?id=1386412863)

* [Awesome Inventory](https://steamcommunity.com/sharedfiles/filedetails/?id=2050289408)
   
* [Alpha Animals](https://steamcommunity.com/sharedfiles/filedetails/?id=1541721856)  

* [Hospitality](https://steamcommunity.com/sharedfiles/filedetails/?id=753498552)

* [Project RimFactory Revived](https://steamcommunity.com/sharedfiles/filedetails/?id=2033979700)

* [Roads of the Rim (Continued)](https://steamcommunity.com/sharedfiles/filedetails/?id=2280318231) 

* [Share The Load](https://steamcommunity.com/sharedfiles/filedetails/?id=1356838246)

* [What the hack?!](https://steamcommunity.com/sharedfiles/filedetails/?id=1505914869)   

* [Zombieland](https://steamcommunity.com/sharedfiles/filedetails/?id=928376710)


1.3.1




* [Power++](https://steamcommunity.com/sharedfiles/filedetails/?id=1771402217)  
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)     
  > [`2`|`1`|`1`] `7.5.2021` `1.3.X`    
   
  > Additional testing is required. 



* [Adeptus Mechanicus: Armoury](https://steamcommunity.com/sharedfiles/filedetails/?id=1541438614)
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)     
  > [`1`|`3`|`1`] `7.5.2021` `1.3.X`    

  > Tracked Issues:    
  > [#371](https://github.com/cseelhoff/RimThreaded/issues/371) `Closed`   `20.4.2021`        


* [Hair Modding Plus](https://steamcommunity.com/sharedfiles/filedetails/?id=2114832515)  
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)     
  > [`1`|`2`|`2`] `7.5.2021` `1.3.X`      

  > Tracked Issues:    
  > [#458](https://github.com/cseelhoff/RimThreaded/issues/458) `Closed`   `20.4.2021` `Eldulac`    

  > Causes the game to lock in certain situations. [`???`](https://discord.com/channels/754090371654483999/789343958727786557/809553705150054450)   



* [More Faction Interaction (Continued)](https://steamcommunity.com/sharedfiles/filedetails/?id=2379076640) **(Testers couldn't replicate the issues!)**  
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)    
  > [`5`|`3`|`17`] `7.5.2021` `1.3.X`    
    
  > Tracked Issues:    
  >[#466](https://github.com/cseelhoff/RimThreaded/issues/466) `Closed`   `20.4.2021` `bababooeyy` `Eldulac`        

* [Smart Medicine](https://steamcommunity.com/sharedfiles/filedetails/?id=1309994319)
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)     
  > [`7`|`6`|`1`] `7.5.2021` `1.3.X`        

  > Tracked Issues:    
  > [#397](https://github.com/cseelhoff/RimThreaded/issues/397) `Closed` `20.4.2021` `15adhami`   

* [Suppression](https://steamcommunity.com/sharedfiles/filedetails/?id=2016866580) **(Works with RimThreaded 1.3.0)**
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)   
  > [`5`|`1`|`1`] `7.5.2021` `1.3.X`    

* [Children, school and learning](https://steamcommunity.com/sharedfiles/filedetails/?id=1541438230)
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)   
  > [`4`|`4`|`6`] `7.5.2021` `1.3.X`    

* [Enhanced Combat Sounds](https://steamcommunity.com/sharedfiles/filedetails/?id=2095586726) 
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)   
  > [`3`|`1`|`1`] `7.5.2021` `1.3.X`      

* [[KV] Path Avoid](https://steamcommunity.com/sharedfiles/filedetails/?id=1180719857)  
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)   
  > [`4`|`1`|`1`] `7.5.2021` `1.3.X`      
 
* [Smarter Construction](https://steamcommunity.com/sharedfiles/filedetails/?id=2202185773)  
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)   
  > [`40`|`3`|`1`] `7.5.2021` `1.3.X`    
  
* [Jobs of Opportunity (While You're Up)](https://steamcommunity.com/sharedfiles/filedetails/?id=2034960453) **(Works with RimThreaded 1.3.1.3)**
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)   
  > [`27`|`2`|`5`] `7.5.2021` `1.3.X`     
  > Tracked Issues:   
  > [#449](https://github.com/cseelhoff/RimThreaded/issues/449) `Closed` `20.4.2021` `Niilo007`   

* [Dubs Bad Hygiene](https://steamcommunity.com/sharedfiles/filedetails/?id=836308268) **(Door issue seems to have been fixed on their end.)**
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)   
  > [`28`|`6`|`3`] `7.5.2021` `1.3.X`      

  > Tracked Issues:   
  > [#416](https://github.com/cseelhoff/RimThreaded/issues/416) `Closed` `20.4.2021` `Niilo007` `Nextia-Git`     
  > [#243](https://github.com/cseelhoff/RimThreaded/issues/243) `Closed` `20.4.2021` `Niilo007`  

* [Insulation (Continued)](https://steamcommunity.com/sharedfiles/filedetails/?id=2196454890) **(Mod has been patched to work with RimThreaded.)**
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)   
  > [`1`|`1`|`2`] `7.5.2021` `1.3.X`      

  > Tracked Issues:   
  > [#446](https://github.com/cseelhoff/RimThreaded/issues/446) `Closed` `20.4.2021` `Niilo007`  

* [Gradient Hair](https://steamcommunity.com/sharedfiles/filedetails/?id=1687053679)  
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)    
  > [`9`|`1`|`2`] `7.5.2021` `1.3.X`    

* [Communicable Diseases [1.2]](https://steamcommunity.com/sharedfiles/filedetails/?id=2016577520)  
  > [User Votes:](https://discord.com/channels/754090371654483999/784882438627131392)   
  > [`1`|`1`|`1`] `7.5.2021` `1.3.X`      

  > Tracked Issues:   
  > [#320](https://github.com/cseelhoff/RimThreaded/issues/320) `Closed` `20.4.2021` `Eldulac`      
------------------------------------------------------