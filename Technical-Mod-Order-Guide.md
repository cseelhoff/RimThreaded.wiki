<!--##########(COMMENT START) (COMMENT START) (COMMENT START) (COMMENT START)############################


you load it, then check the hugslib log, it'll show the harmony initialization with all the methods being patched and how those patches happen


those are harmony mods, generally speaking should go with the rest of the harmony mods for initialization purpuses but yayo, simple side arms, prison labor, are relatively small and not overencompasing that could be loaded "latter"
dubs bad hygiene is large, needs to be initialized relatively soon.


now, all those harmony mods, you need to know if they're doing prefixes, postfixes or transpiles. The ones doing postfixes, can overwrite each other
the ones doing prefixes, you probably want to load last. And the ones doing transpiles are going to be a challenge. The only 2 mods i've seen doing transpiles are Rimthreaded and RJW

##############(COMMENT END) (COMMENT END) (COMMENT END) (COMMENT END)#################################-->
---

* [Home](https://github.com/cseelhoff/RimThreaded/wiki)
* For Users
  * [Q&A](https://github.com/cseelhoff/RimThreaded/wiki/Q&A)
  * [Features](https://github.com/cseelhoff/RimThreaded/wiki/Features)
  * [Community Modpack](https://github.com/pastorismylord/Community-Modpack)
  * [RT Known Issues & Roadmap](https://github.com/cseelhoff/RimThreaded/projects/1?fullscreen=true)  
    * [New Bug Report](https://github.com/cseelhoff/RimThreaded/issues/new/choose)
  * [Mod Order Guide](https://github.com/cseelhoff/RimThreaded/wiki/Mod-Order-Guide)
    * [Recommended Mod Order Guide](https://rwom.fandom.com/wiki/Mod_Order_Guide)  
  * [Mod Compatibility](https://github.com/cseelhoff/RimThreaded/wiki/Mod-Compatibility)
    * [Known Mod Compatibility Issues](https://github.com/cseelhoff/RimThreaded/projects/3?fullscreen=true)

---
* Load Order
  * Pre Core
    * Harmony
  * Core
    * Core
    * Royalty
  * Libraries
    * HugsLib
    * JecsTools
    * ToolBox
  * Harmony Mods
    * Post
    * Pre
    * Trans
  * ?
  * ?
  * Bottom
    * RimThreaded

---
# Harmony Mods

![Harmony](https://github.com/Niilo007/RimThreaded-Stuff/blob/main/GitHub%20RT%20Files/Order%20Guide/Harmony1.JPG)

## ?

* [D] Ignorance Is Bliss
* [KV] Consolidated Traits
* [KV] More Trait Slots
* [KV] Path Avoid
* [KV] RimFridge
* [KV] Save Storage, Outfit, Crafting, Drug, & Operation Settings
* [KV] Show Hair With Hats or Hide All Hats
* [SYR] Scar Removal Plus
* [SYR] Set Up Camp
* [XND] Tiny Tweaks (Continued)

## 1

* 4M Mehni's Misc Modifications [1.2]

## A

* Amnabi's Flags
* Animal Tab
* Architect Expanded - Fences
* Area Inclusion & Exclusion
* Auto Seller
* Auto-Cut Blight

## B

* Better Infestations 1.2
* Better Map Sizes
* Better Message Placement (Continued)
* BetterLoading
* Billy's Improved Caravan Formation (Continued)
* Blueprints
* Brrr and Phew (Continued)
* Build From Inventory

## C

* Camera+
* CM Color Coded Mood Bar [1.1+]
* Colony Manager
* Combat Training - Forked
* Common Sense
* Compact Hediffs

## D

* D9 Framework
* Drug Policy Fix (Continued)
* Drug Response (Continued)
* Dub's Paint Shop
* Dubs Bad Hygiene
* Dubs Break Mod

## E

* Empire
* Expanded Roofing

## F

* Fire Extinguisher (Continued)
* Fire Warden (Continued)
* Fluffy Breakdowns
* Food Alert (Continued)

## G

* Gimmicks (Continued)
* Grazing Lands
* Grouped Pawns Lists
* Guards For Me

## H

* HugsLib
* Hunt for Me
* [Humanoid Alien Races 2.0](https://steamcommunity.com/sharedfiles/filedetails/?id=839005762)
  * Post
  * Pre
  * Trans

## I

* Ignite Everything
* Immunities Reset (Continued)
* Insulation (Continued)
* Interaction Bubbles

## J

* Jobs of Opportunity (While You're Up)

## K

## L

* Less Arbitrary Surgery (Continued)
* Level Up!
* Life Support Continued [1.1][1.2]
* Loading In Progress
* Locks

## M

* Meals On Wheels
* Medical Supplements (Continued)
* Medical System Expansion 2
* Mod Manager
* ModCheck (Continued)
* ModDiff
* More Planning
* More Vanilla Biomes

## N

* No Debris 1.1/1.2

## O

* Omni Core Drill

## P

* Parallel Power Grid (Parallel Conduits)
* Pawn Badge Fan Fork
* Pharmacist
* Pick Up And Haul (Continued)
* Power Logic
* Power++
* Prepare Landing
* Prepatcher
* [Prison Labor](https://steamcommunity.com/sharedfiles/filedetails/?id=1899474310)
  * Post
  * Pre
  * Trans
* Project RimFactory Lite

## Q

* Quality Of Building
* QualityBuilder
* Questionable Ethics Enhanced

## R

* Raiders Never Die (Continued)
* RenameColony
* Reorderer
* Replace Stuff
* ResearchPal - Forked
* Rimatomics
* Rimefeller
* RimThreaded [1.2]
* Rimworld Search Agency (Continued)
* Roads of the Rim (Continued)
* RT Fuse
* RT Solar Flare Shield
* RWLayout

## S

* Safely Hidden Away
* [Save Our Ship 2](https://steamcommunity.com/sharedfiles/filedetails/?id=1909914131)
  * Post
  * Pre
* Selectable Sculpture Graphic
* Share The Load
* Show Draftees Weapon
* Simple sidearms
* Smart Medicine
* Smarter Construction
* SRTS Expanded
* Stabilize
* Stockpile Stack Limit (Continued)
* Stuffed Floors
* Suppression

## T

* [TD Enhancement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=1339135272)
  * Post
  * Pre
  * Trans
* Thick Armor
* Trade Ships Drop Spot

## U

* Ugh You Got Me
* Use Bedrolls
* Use Minified Buildings

## V

* Vanilla Events Expanded
* Vanilla Expanded Framework
* Vanilla Factions Expanded - Medieval
* Vanilla Fishing Expanded
* Vanilla Plants Expanded
* Vanilla Textures Expanded

## W

* Wearing Armor Info
* Where's My Bed?
* Work Tab
* World Map Beautification Project

## X

## Y

* Yayo's Combat 3

## Z

---

# Post:

<details>
<summary>[Humanoid Alien Races 2.0]</summary> 

* AlienRace.HarmonyPatches.CanBingeNowPostfix
* AlienRace.HarmonyPatches.RandomHediffsToGainOnBirthdayPostfix
* AlienRace.HarmonyPatches.PawnAllowedToStartAnewPostfix

</details>  

<details>
<summary>SOS2</summary>    

* SaveOurShip2.FixOutdoorTemp+NoClaimingEnemyShip.Nope
* SaveOurShip2.FixOutdoorTemp+NotifyCombatManager.ReplaceShipPart
* SaveOurShip2.FixOutdoorTemp+TorpedoesCanBeLoaded.CheckThisOneToo
* SaveOurShip2.FixOutdoorTemp+UpdateCasketGraphicsB.UpdateIt
* SaveOurShip2.FixOutdoorTemp+AllowCrittersleepCaskets.CrittersCanSleepToo
* SaveOurShip2.FixOutdoorTemp+CantEnterCryptonest.AlsoNope
* SaveOurShip2.FixOutdoorTemp+UpdateCasketGraphicsA.UpdateIt
* SaveOurShip2.OtherGizmoFix.AddTheStuffToTheYieldReturnedEnumeratorThingy

</details>  

<details>
<summary>VE</summary>    

* VFESecurity.Patch_Building+PreApplyDamage.Postfix
* VFESecurity.Patch_Building_TurretGun+DrawExtraSelectionOverlays.Postfix
* VFESecurity.Patch_Building_TurretGun+OrderAttack.Postfix
* VFE.Mechanoids.HarmonyPatches.MachinesCannotJoinCaravans.Postfix
* VanillaTraitsExpanded.GetTicksPerMove_Patch.Postfix

</details>  

<details>
<summary>MapReroll</summary>  

* [-10]MapReroll.Patches.DeterministicGenerationPatcher.PopDeterministicRandState

</details>  


<details>
<summary>[TD Enhancement Pack]</summary>   

* TD_Enhancement_Pack.Alerts.AlertPatchNameMap_Food.Postfix
* TD_Enhancement_Pack.Alerts.AlertPatchNameMap_Medicine.Postfix
* TD_Enhancement_Pack.NotifyEveryoneAreaRemoved_Patch.Postfix
* TD_Enhancement_Pack.TryMakeNewAllowed_Patch.Postfix
* TD_Enhancement_Pack.AreaOrder.Postfix
* TD_Enhancement_Pack.DoNotHarvest_Building_Gizmo.Postfix
* TD_Enhancement_Pack.BuildingStorage_GetGizmos_Patch.InsertUrgentRefillGizmos,

</details>  

<details>
<summary>[Prison Labor]</summary>  

* PrisonLabor.HarmonyPatches.Patches_LaborArea.AddLaborAreaPatch.Postfix
* PrisonLabor.HarmonyPatches.Patches_BillAssignation.Patch_ExposeBillGroup.Postfix
* PrisonLabor.HarmonyPatches.Patches_BillAssignation.Patch_RemoveBillFromUtility.Postfix
* PrisonLabor.HarmonyPatches.Patches_BillAssignation.Patch_Bill_ProductionWithUft.Postfix
* PrisonLabor.HarmonyPatches.Patches_Construction.Patch_BlueprintsForPlayerFaction.Postfix

</details>   

RoadsOfTheRim.Patch_Alert_CaravanIdle_GetExplanation.Postfix
RoadsOfTheRim.Patch_Alert_CaravanIdle_GetReport.Postfix

SimpleSidearms.intercepts.Alert_HunterLacksRangedWeapon_HuntersWithoutRangedWeapon_Postfix.HuntersWithoutRangedWeapon
SimpleSidearms.intercepts.AutoUndrafter_AutoUndraftTick_Postfix.AutoUndraftTick

SmartMedicine.StockUp.LowMedicineWarning.Postfix

ProjectRimFactory.Common.HarmonyPatches.Alert_NeedBatteries_NeedBatteries_Patch.Postfix

AreaInclusionExclusion.Patches.AreaPatches.InvertPostfix
AreaInclusionExclusion.Patches.AreaPatches.MarkDirtyPostfix
AreaInclusionExclusion.Patches.AreaManagerPatches.AreaManagerUpdatePostfix
AreaInclusionExclusion.Patches.AreaManagerPatches.ExposeDataPostfix

GiddyUpCore.Harmony.ArmorUtility_ApplyArmor.Postfix,
GiddyUpCore.Harmony.ArmorUtility_ApplyArmor.Postfix
GiddyUpCore.Harmony.Building_Door_get_BlockedOpenMomentary.Postfix

Mehni.Misc.Modifications.HarmonyPatches.StayWhereIPutYou_Postfix

MSE2.BackCompatibility.ConvertDefNames.Convert
MSE2.HarmonyPatches.Bill_IsFixedOrAllowedIngredient.CheckForTargetLimb

BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded

Rimefeller.HarmonyPatches+Harmony_IsCheapWallStuff.Postfix

Bubbles.Patch.Verse_BattleLog_Add.Postfix

QEthics.HarmonyPatches+AddBill_Patch.AddBillPostfix
QEthics.HarmonyPatches+DeleteBill_Patch.DeleteBillPostfix,

Replace_Stuff.NewThing.NewThingDeconstructWork_Blueprint.Postfix
Replace_Stuff.Replace.DisableWorkbench.Postfix

MinifyEverything.MinifyEverything.AfterInstall

QualityOfBuilding.QualityOfBuildingBlueprint_InstallPatch.Postfix

DubsBadHygiene.Patches.HarmonyPatches.ForceAllowPlaceOver_Postfix
DubsBadHygiene.Patches.HarmonyPatches.PlantGrowerCanAcceptSowNow_Postfix

SaveStorageSettings.Patch_Building_GetGizmos.Postfix
SaveStorageSettings.Patch_BuildingStorage_GetGizmos.Postfix

UseBedrolls.TempBedGizmo.Postfix,
UseBedrolls.TravelerBedGizmo.Postfix
UseBedrolls.RemoveAllOwners_Patch.Postfix

DubRoss.Harmony_BedColour.Postfix

Locks.HarmonyPatches.Patch_RemoveLockData.Postfix
Locks.HarmonyPatches.Patch_AddLockDataToSave.Postfix

LWM.DeepStorage.PatchDisplay_Notify_ReceivedThing.Postfix
LWM.DeepStorage.PatchDisplay_SpawnSetup.Postfix

CameraPlus.CameraDriver_CalculateCurInputDollyVect_Patch.Postfix

SRTS.StartUp.LaunchAndBombGizmosPassthrough,

Syrchalis_SetUpCamp.GetGizmosPatch.GetGizmosPostfix,

RoadsOfTheRim.Patch_Caravan_GetGizmos.Postfix,
RoadsOfTheRim.Patch_Caravan_GetInspectString.Postfix

# Pre:

<details>
<summary>[Humanoid Alien Races 2.0]</summary>  

* AlienRace.HarmonyPatches.GenerateRandomOldAgeInjuriesPrefix
* Androids.HarmonyPatches.CompatPatch_Boredom_GetReport
* Androids.HarmonyPatches.Patch_Caravan_NightResting

</details>   

<details>
<summary>SOS2</summary>    

* SaveOurShip2.FixOutdoorTemp+NotifyCombatManager.ShipPartIsDestroyed
* SaveOurShip2.FixOutdoorTemp+EggsDontHatch.Nope
* SaveOurShip2.FixOutdoorTemp+AllowCrittersleepCaskets.BlockExecution
* SaveOurShip2.FixOutdoorTemp+CantEnterCryptonest.Nope
* SaveOurShip2.FixOutdoorTemp+HardpointsHelpTurrets.Prefix
* SaveOurShip2.FixOutdoorTemp+NoVentingToSpace.Prefix

</details>  

<details>
<summary>VE</summary>    

* VFECore.Patch_ArmorUtility+GetPostArmorDamage.Prefix   
* VFEMedieval.Patch_BackCompatibility+BackCompatibleDefName.Prefix      
* VanillaTraitsExpanded.PawnAllowedToStartAnew_Patch.Prefix     
* VFESecurity.Patch_Building_TurretGun+TryStartShootSomething.Prefix   

</details>  

<details>
<summary>MapReroll</summary>  

* MapReroll.Patches.ActiveDropPod_PodOpen_Patch.RecordPodContents
* [10]MapReroll.Patches.DeterministicGenerationPatcher.DeterministicBeachSetup
* MapReroll.Patches.CaravanEnterMapUtility_Enter_Patch.RecordPlayerAddedMapThings

</details>   

<details>
<summary>[TD Enhancement Pack]</summary>  

* TD_Enhancement_Pack.AreaManager_CanMakeNewAllowed.Prefix
* TD_Enhancement_Pack.NeverHomeArea.Prefix

</details>   

<details>
<summary>[Prison Labor]</summary>  

* PrisonLabor.HarmonyPatches.Patches_BillAssignation.Patch_Bill_ProductionWithUft.Prefix

</details>   

ProstheticNoMissingBodyParts.Patch_ApparelUtility_HasPartsToWear.Prefix

AreaInclusionExclusion.Patches.AreaPatches.MarkForDrawPrefix
AreaInclusionExclusion.Patches.AreaAllowedGUIPatches.DoAreaSelectorPrefix
AreaInclusionExclusion.Patches.AreaManagerPatches.NotifyEveryoneAreaRemovedPrefix

DubsBadHygiene.Patches.HarmonyPatches+H_UpdateAllAreasLinks.Prefix
DubsBadHygiene.Patches.HarmonyPatches.PlantGrowerTickRare_Prefix

AvoidFriendlyFire.AttackTargetFinder_BestAttackTarget_Patch.Prefix

VanillaBiomes.VanillaBiomesPatches.BeachMaker_Prefix,

LWM.DeepStorage.PatchBeautyUtilityCellBeauty.Prefix
[800]LWM.DeepStorage.Patch_Building_DeSpawn_For_Building_Storage.Prefix

QEthics.HarmonyPatches+GetWorkgiver_Patch.GetWorkgiver_Prefix

Replace_Stuff.PlaceBridges.CancelBlueprint.Prefix,
Replace_Stuff.DestroyedRestore.BlueprintRemoval.Prefix
Replace_Stuff.Replace.DisableTurret.Prefix,

UseBedrolls.BedDeSpawnRemove.Prefix
UseBedrolls.CaravanBedrollSharer.Prefix,

RimFridge.Patch_Building_NutrientPasteDispenser_FindFeedInAnyHopper.Prefix
RimFridge.Patch_Building_NutrientPasteDispenser_HasEnoughFeedstockInHoppers.Prefix

D9Framework.OrbitalTradeHook+TradeableCellsPatch.Prefix

ProjectRimFactory.Common.HarmonyPatches.Patch_Building_Storage_Accepts.Prefix

yayoCombat.patch_Building_TurretGun_MakeGun.Prefix,
yayoCombat.patch_Building_TurretGun_MakeGun.Prefix

[800]FireExt.BTG_TryFindNewTarget_PrePatch.PreFix

SuppressionMod.Patch_Bullet_Impact.BulletImpactStuff

CameraPlus.CameraDriver_CurrentZoom_Patch.Prefix

Cities.CaravanArrivalAction_OfferGifts_CanOfferGiftsTo.Prefix
Cities.CaravanEnterMapUtility_GetEnterCell.Prefix

GiddyUpCaravan.Harmony.CaravanTicksPerMoveUtility_GetTicksPerMove.Prefix

BetterLoading.Stage.InitialLoad.StageInitMods.OnActivatorCreateInstance
BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded

SRTS.HarmonyTest_dp.Prefix

# Trans:

<details>
<summary>[Humanoid Alien Races 2.0]</summary>  

* AlienRace.HarmonyPatches.BodyReferenceTranspiler
* AlienRace.HarmonyPatches.BodyReferenceTranspiler
* AlienRace.HarmonyPatches.BodyReferenceTranspiler

</details>  

<details>
<summary>VE</summary>    

* VFECore.Patch_ArmorUtility+ApplyArmor.Transpiler
* VFESecurity.Patch_AttackTargetFinder+manual_BestAttackTarget.Transpiler,  
* VFESecurity.Patch_AttackTargetFinder+BestShootTargetFromCurrentPosition.Transpiler  
* VFESecurity.Patch_Building_Trap+Spring.Transpiler  

</details>  

<details>
<summary>[TD Enhancement Pack]</summary>   

* TD_Enhancement_Pack.DoAreaSelector_Patch.Transpiler
* TD_Enhancement_Pack.DoAllowedAreaSelectors_Patch.Transpiler
* TD_Enhancement_Pack.ZoomToMouse.Transpiler
* TD_Enhancement_Pack.TradeRequestWorstFirst.Transpiler

</details>  

<details>
<summary>[Prison Labor]</summary>  

* PrisonLabor.HarmonyPatches.Patches_AssignBed.Patch_AssignPrisonersToBed.Transpiler

</details>   

TinyTweaks.Patch_Alert_ColonistNeedsTend+Get_NeedingColonists.Transpiler

AreaInclusionExclusion.Patches.AreaAllowedGUIPatches.DoAllowedAreaSelectorsTranspiler
AreaInclusionExclusion.Patches.AreaPatches.ItemPropertyGetterTranspiler

ThickArmor.GetPostArmorDamage_Patch.Transpiler

Replace_Stuff.OverMineable.BlueprintToFrameUnderRock.Transpiler
Replace_Stuff.CoolersOverWalls.WideVentLocationTemp.Transpiler

Locks.HarmonyPatches.Patch_AddLockGizmoToDoors.Transpiler
Locks.HarmonyPatches.Patch_InjectLockCheck.Transpiler

CommonSense.RandomIngredients+GenRecipe_TryDispenseFood_CommonSensePatch.CleanIngList

CameraPlus.CameraDriver_ApplyPositionToGameObject_Patch.Transpiler
CameraPlus.CameraDriver_Update_Patch.Transpiler,
CameraPlus.CameraDriver_CurrentViewRect_Patch.Transpiler

GiddyUpRideAndRoll.Harmony.CaravanEnterMapUtility_Enter.Transpiler

---