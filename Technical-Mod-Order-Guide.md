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
# Harmony Mods
* Prepatcher
* BetterLoading
* ModCheck (Continued)
* SRTS Expanded
* HugsLib
* Mod Manager
* D9 Framework
* Vanilla Expanded Framework
* RWLayout
* ModDiff
* Camera+
* More Vanilla Biomes
* Prepare Landing
* Better Map Sizes
* [KV] More Trait Slots
* [KV] Consolidated Traits
* [SYR] Scar Removal Plus
* Questionable Ethics Enhanced
* Life Support Continued [1.1][1.2]
* Medical Supplements (Continued)
* Medical System Expansion 2
* Prison Labor
* Dubs Bad Hygiene
* Simple sidearms
* Yayo's Combat 3
* Brrr and Phew (Continued)
* Use Bedrolls
* Smart Medicine
* Meals On Wheels
* Replace Stuff
* Share The Load
* Build From Inventory
* Smarter Construction
* Jobs of Opportunity (While You're Up)
* Billy's Improved Caravan Formation (Continued)
* Common Sense
* Ugh You Got Me
* Stabilize
* Dubs Break Mod
* Suppression
* Use Minified Buildings
* [KV] Path Avoid
* Guards For Me
* Raiders Never Die (Continued)
* Hunt for Me
* Ignite Everything
* Where's My Bed?
* [SYR] Set Up Camp
* Auto-Cut Blight
* [KV] Save Storage, Outfit, Crafting, Drug, & Operation Settings
* Selectable Sculpture Graphic
* QualityBuilder
* 4M Mehni's Misc Modifications [1.2]
* Locks
* [D] Ignorance Is Bliss
* Safely Hidden Away
* Area Inclusion & Exclusion
* [KV] Show Hair With Hats or Hide All Hats
* Vanilla Events Expanded
* Fluffy Breakdowns
* ResearchPal - Forked
* Animal Tab
* Work Tab
* Grouped Pawns Lists
* Pharmacist
* Drug Response (Continued)
* Blueprints
* More Planning
* World Map Beautification Project
* No Debris 1.1/1.2
* Interaction Bubbles
* RenameColony
* TD Enhancement Pack
* CM Color Coded Mood Bar [1.1+]
* Pawn Badge Fan Fork
* Show Draftees Weapon
* Wearing Armor Info
* Compact Hediffs
* Better Message Placement (Continued)
* Food Alert (Continued)
* Rimworld Search Agency (Continued)
* Reorderer
* Level Up!
* Drug Policy Fix (Continued)
* Immunities Reset (Continued)
* Grazing Lands
* Less Arbitrary Surgery (Continued)
* Loading In Progress
* Thick Armor
* Amnabi's Flags
* Dub's Paint Shop
* Architect Expanded - Fences
* Roads of the Rim (Continued)
* Auto Seller
* Colony Manager
* Empire
* Rimatomics
* Rimefeller
* Save Our Ship 2
* Project RimFactory Lite
* Omni Core Drill
* [KV] RimFridge
* Pick Up And Haul (Continued)
* Stockpile Stack Limit (Continued)
* Expanded Roofing
* Stuffed Floors
* Trade Ships Drop Spot
* Insulation (Continued)
* RT Fuse
* RT Solar Flare Shield
* Power Logic
* Power++
* Parallel Power Grid (Parallel Conduits)
* Gimmicks (Continued)
* Fire Extinguisher (Continued)
* Fire Warden (Continued)
* Combat Training - Forked
* [XND] Tiny Tweaks (Continued)
* Vanilla Fishing Expanded
* Vanilla Plants Expanded
* Vanilla Factions Expanded - Medieval
* Better Infestations 1.2
* Vanilla Textures Expanded
* Quality Of Building
* RimThreaded [1.2]

---

# Pre:

<details>
<summary>AlienRace</summary>  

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
<summary>TD_Enhancement</summary>  

* TD_Enhancement_Pack.AreaManager_CanMakeNewAllowed.Prefix
* TD_Enhancement_Pack.NeverHomeArea.Prefix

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

PrisonLabor.HarmonyPatches.Patches_BillAssignation.Patch_Bill_ProductionWithUft.Prefix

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

# Post:

<details>
<summary>AlienRace</summary> 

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
<summary>TD_Enhancement</summary>   

* TD_Enhancement_Pack.Alerts.AlertPatchNameMap_Food.Postfix
* TD_Enhancement_Pack.Alerts.AlertPatchNameMap_Medicine.Postfix
* TD_Enhancement_Pack.NotifyEveryoneAreaRemoved_Patch.Postfix
* TD_Enhancement_Pack.TryMakeNewAllowed_Patch.Postfix
* TD_Enhancement_Pack.AreaOrder.Postfix
* TD_Enhancement_Pack.DoNotHarvest_Building_Gizmo.Postfix
* TD_Enhancement_Pack.BuildingStorage_GetGizmos_Patch.InsertUrgentRefillGizmos,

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

PrisonLabor.HarmonyPatches.Patches_LaborArea.AddLaborAreaPatch.Postfix
PrisonLabor.HarmonyPatches.Patches_BillAssignation.Patch_ExposeBillGroup.Postfix
PrisonLabor.HarmonyPatches.Patches_BillAssignation.Patch_RemoveBillFromUtility.Postfix
PrisonLabor.HarmonyPatches.Patches_BillAssignation.Patch_Bill_ProductionWithUft.Postfix
PrisonLabor.HarmonyPatches.Patches_Construction.Patch_BlueprintsForPlayerFaction.Postfix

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

# Trans:

<details>
<summary>AlienRace</summary>  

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
<summary>TD_Enhancement</summary>   

* TD_Enhancement_Pack.DoAreaSelector_Patch.Transpiler
* TD_Enhancement_Pack.DoAllowedAreaSelectors_Patch.Transpiler
* TD_Enhancement_Pack.ZoomToMouse.Transpiler
* TD_Enhancement_Pack.TradeRequestWorstFirst.Transpiler

</details>  

TinyTweaks.Patch_Alert_ColonistNeedsTend+Get_NeedingColonists.Transpiler

AreaInclusionExclusion.Patches.AreaAllowedGUIPatches.DoAllowedAreaSelectorsTranspiler
AreaInclusionExclusion.Patches.AreaPatches.ItemPropertyGetterTranspiler

ThickArmor.GetPostArmorDamage_Patch.Transpiler

Replace_Stuff.OverMineable.BlueprintToFrameUnderRock.Transpiler
Replace_Stuff.CoolersOverWalls.WideVentLocationTemp.Transpiler

PrisonLabor.HarmonyPatches.Patches_AssignBed.Patch_AssignPrisonersToBed.Transpiler

Locks.HarmonyPatches.Patch_AddLockGizmoToDoors.Transpiler
Locks.HarmonyPatches.Patch_InjectLockCheck.Transpiler

CommonSense.RandomIngredients+GenRecipe_TryDispenseFood_CommonSensePatch.CleanIngList

CameraPlus.CameraDriver_ApplyPositionToGameObject_Patch.Transpiler
CameraPlus.CameraDriver_Update_Patch.Transpiler,
CameraPlus.CameraDriver_CurrentViewRect_Patch.Transpiler

GiddyUpRideAndRoll.Harmony.CaravanEnterMapUtility_Enter.Transpiler