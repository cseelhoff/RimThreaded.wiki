<!--##########(COMMENT START) (COMMENT START) (COMMENT START) (COMMENT START)############################
-------------------------------------------------------------------
you load it, then check the hugslib log, it'll show the harmony initialization with all the methods being patched and how those patches happen

those are harmony mods, generally speaking should go with the rest of the harmony mods for initialization purpuses but yayo, simple side arms, prison labor, are relatively small and not overencompasing that could be loaded "latter"
dubs bad hygiene is large, needs to be initialized relatively soon.

now, all those harmony mods, you need to know if they're doing prefixes, postfixes or transpiles. The ones doing postfixes, can overwrite each other
the ones doing prefixes, you probably want to load last. And the ones doing transpiles are going to be a challenge. The only 2 mods i've seen doing transpiles are Rimthreaded and RJW
-------------------------------------------------------------------



Please leave notes here!




-------------------------------------------------------------------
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
  * ?
   <details>
   <summary>Texture Replacers</summary> 

  *
     * Greenworld
     * Snowy Trees
     * Bionic icons
     * More Sculpture
     * World Map Beautification Project
       * World Map Beautification Project - for More Vanilla Biomes
     * Better Vanilla Masking
     * Better Roads
     * High quality textures
     * No Debris 1.1/1.2
   </details>
   <details>
   <summary>Bottom</summary> 

  *
    * RimThreaded
   </details>
    



---

# Checking For Harmony Patches

## 1. Open RimPy.
![RimPy](https://github.com/Niilo007/RimThreaded-Stuff/blob/main/GitHub%20RT%20Files/Order%20Guide/RimPy.JPG)

## 2. Load Rimworld with mods.
* Load Rimworld with all the mods that you plan to play with.

## 3. Press `Control` + `Alt` + `F12`.
* When Rimworld is done loading, Press `Control` + `Alt` + `F12` in the main menu.

## 4. Press `Log analyzer` in RimPy.
![Log analyzer](https://github.com/Niilo007/RimThreaded-Stuff/blob/main/GitHub%20RT%20Files/Order%20Guide/RimPyLog%20(2).JPG)

## 5. Go to Harmony patches.
![Harmony patches](https://github.com/Niilo007/RimThreaded-Stuff/blob/main/GitHub%20RT%20Files/Order%20Guide/Rimpy%20Harmony.jpg)

## 6. You can now see all the things that your mods patch.
![All Patches](https://github.com/Niilo007/RimThreaded-Stuff/blob/main/GitHub%20RT%20Files/Order%20Guide/All%20Harmony%20Patches.JPG)

## 7. You can search for patches or mods.
![Hospitality](https://github.com/Niilo007/RimThreaded-Stuff/blob/main/GitHub%20RT%20Files/Order%20Guide/Hospitality%20Harmony.JPG)

---

# Harmony Mods

![Harmony](https://github.com/Niilo007/RimThreaded-Stuff/blob/main/GitHub%20RT%20Files/Order%20Guide/Harmony1.JPG)

## ?

#### [D] Ignorance Is Bliss
<details>
<summary>Post</summary> 

* DIgnoranceIsBliss.Core_Patches.Patch_PawnsArriveCanFireNowSub_Postfix.Postfix
* DIgnoranceIsBliss.Core_Patches.Patch_FactionCanBeGroupSource_Postfix.Postfix
* DIgnoranceIsBliss.Core_Patches.Patch_FinishProject_Postfix.Postfix
* DIgnoranceIsBliss.Core_Patches.Patch_UsableIncidentsInCategory_Postfix.Postfix

</details>  
<details>
<summary>Pre</summary> 

* DIgnoranceIsBliss.Patch_TryGetRandomFactionForCombatPawnGroup_Prefix.Prefix
* DIgnoranceIsBliss.Core_Patches.Patch_CanRun_Prefix.Prefix

</details>  

#### [KV] Consolidated Traits
<details>
<summary>Post</summary> 

* ConsolidatedTraits.Patch_GameComponentUtility_LoadedGame.Postfix
* ConsolidatedTraits.Patch_GameComponentUtility_StartedNewGame.Postfix

</details>  

#### [KV] More Trait Slots
<details>
<summary>Trans</summary> 

* [700]MoreTraitSlots.PawnGenerator_GenerateTraits.Transpiler,

</details>  

#### [KV] Path Avoid
<details>
<summary>Post</summary> 

* [800]PathAvoid.Patch_Game_InitNewGame.Postfix
* PathAvoid.Patch_PawnUtility_GetAvoidGrid.Postfix
* [800]PathAvoid.Patch_SavedGameLoaderNow_LoadGameFromSaveFileNow.Postfix

</details>  
<details>
<summary>Pre</summary> 

* PathAvoid.Patch_Map_ExposeData.Prefix
* PathAvoid.Patch_MapGenerator_GenerateMap.Prefix

</details>  

#### [KV] RimFridge
<details>
<summary>Post</summary> 

* RimFridge.Patch_FoodUtility_TryFindBestFoodSourceFor.Postfix,
* RimFridge.Patch_GameComponentUtility_LoadedGame.Postfix
* RimFridge.Patch_GameComponentUtility_StartedNewGame.Postfix
* RimFridge.Patch_PassingShip_TryOpenComms.Postfix

</details>  
<details>
<summary>Pre</summary> 

* RimFridge.Patch_Building_NutrientPasteDispenser_FindFeedInAnyHopper.Prefix
* RimFridge.Patch_Building_NutrientPasteDispenser_HasEnoughFeedstockInHoppers.Prefix
* RimFridge.Patch_ReachabilityUtility_CanReach.Prefix
* RimFridge.Patch_Thing_AmbientTemperature.Prefix

</details>  

#### [KV] Save Storage, Outfit, Crafting, Drug, & Operation Settings
<details>
<summary>Post</summary> 

* SaveStorageSettings.Patch_Building_GetGizmos.Postfix
* SaveStorageSettings.Patch_BuildingStorage_GetGizmos.Postfix
* SaveStorageSettings.Patch_Dialog_Dialog_ManageDrugPolicies.Postfix
* SaveStorageSettings.Patch_Dialog_ManageOutfits_DoWindowContents.Postfix
* SaveStorageSettings.Patch_Pawn_GetGizmos.Postfix,
* SaveStorageSettings.Patch_Zone_Stockpile_GetGizmos.Postfix

</details>  

#### [KV] Show Hair With Hats or Hide All Hats
<details>
<summary>Post</summary> 

* ShowHair.Patch_Game_InitNewGame.Postfix
* ShowHair.Patch_PawnRenderer_RenderPawnInternal.Postfix
* [0]ShowHair.Patch_SavedGameLoader_LoadGameFromSaveFileNow.Postfix

</details>  
<details>
<summary>Pre</summary> 

* ShowHair.Patch_PawnRenderer_RenderPawnInternal.Prefix

</details>  
<details>
<summary>Trans</summary> 

* [600]ShowHair.Patch_PawnRenderer_RenderPawnInternal.Transpiler

</details>  

#### [SYR] Scar Removal Plus

#### [SYR] Set Up Camp
<details>
<summary>Post</summary> 

* Syrchalis_SetUpCamp.GetGizmosPatch.GetGizmosPostfix,

</details>  

#### [XND] Tiny Tweaks (Continued)
<details>
<summary>Post</summary> 

* TinyTweaks.Patch_CompLaunchable+TryLaunch.Postfix
* TinyTweaks.Patch_CompTerrainPump+CompTickRare.Postfix
* TinyTweaks.Patch_HediffSet+CalculateBleedRate.Postfix
* TinyTweaks.NightOwl_Patches+InteractionWorker_RecruitAttempt_DoRecruit.Postfix
* TinyTweaks.Patch_Pawn_PlayerSettings+Ctor.Postfix
* TinyTweaks.Patch_SkillRecord+Learn.Postfix
* TinyTweaks.NightOwl_Patches+Thing_SpawnSetup.Postfix
* TinyTweaks.Patch_ThingDef+AllRecipes_Getter.Postfix,
* TinyTweaks.Patch_WITab_Caravan_Items+FillTab.Postfix

</details>
<details>
<summary>Pre</summary> 

* TinyTweaks.Patch_CompTerrainPump+CompTickRare.Prefix
* TinyTweaks.Patch_SkillRecord+Interval.Prefix

</details>
<details>
<summary>Trans</summary> 

* TinyTweaks.Patch_Alert_ColonistNeedsTend+Get_NeedingColonists.Transpiler
* TinyTweaks.Patch_Dialog_AdvancedGameConfig+DoWindowContents.Transpiler
* TinyTweaks.Patch_VerbProperties+AdjustedArmorPenetration.Transpiler

</details>

## 1

#### 4M Mehni's Misc Modifications [1.2]
<details>
<summary>Post</summary> 

* Mehni.Misc.Modifications.HarmonyPatches.StayWhereIPutYou_Postfix
* Mehni.Misc.Modifications.HarmonyPatches.YesImAModderStopAskingMe
* Mehni.Misc.Modifications.HarmonyPatches.GetPreyScoreFor_Postfix
* Mehni.Misc.Modifications.HarmonyPatches.FleeTrigger_PostFix
* Mehni.Misc.Modifications.HarmonyPatches.DrawPawnGUIOverlay_Postfix,
* Mehni.Misc.Modifications.HarmonyPatches.HumanFilthChancePerCell_Postfix
* Mehni.Misc.Modifications.HarmonyPatches.DisplayYieldInfo
* Mehni.Misc.Modifications.HarmonyPatches.CanInteractWithAnimal_Postfix

</details>
<details>
<summary>Pre</summary> 

* Mehni.Misc.Modifications.HarmonyPatches.Notify_MessageReceivedThreadedInternal_Prefix
* Mehni.Misc.Modifications.HarmonyPatches.BigManhunterPackFix
* Mehni.Misc.Modifications.HarmonyPatches.ConfigureStartingPawnsDoNextPrefix
* Mehni.Misc.Modifications.HarmonyPatches.NotifyPlayerOfKilledAnimal_Prefix

</details>
<details>
<summary>Trans</summary> 

* Mehni.Misc.Modifications.HarmonyPatches.TranspileDebugSpawn
* Mehni.Misc.Modifications.HarmonyPatches.DoWindowContents_Transpiler
* Mehni.Misc.Modifications.HarmonyPatches.BigHerds_Transpiler
* Mehni.Misc.Modifications.HarmonyPatches.DoThingDef_Transpiler
* Mehni.Misc.Modifications.HarmonyPatches.NewGeneratedStartingPawns_Transpiler

</details>

## A

#### Amnabi's Flags
<details>
<summary>Post</summary> 

* Amnabi.Harmony_Flags.ExpandableWorldObjectsOnGUI
* Amnabi.Harmony_Flags.WearPostPatch
* Amnabi.Harmony_Flags.GenerateFlags

</details>

#### Animal Tab
<details>
<summary>Post</summary> 

* AnimalTab.Patch_GenerateImpliedDefs_PreResolve.Postfix
* AnimalTab.Patch_InjectTrainerSettingsComp.Postfix
* AnimalTab.Patch_InjectTrainerSettingsGizmo.Postfix,
* AnimalTab.Patch_WorkGiver_Tame_JobOnThing.Postfix
* AnimalTab.Patch_WorkGiver_Train_JobOnThing.Postfix

</details>
<details>
<summary>Pre</summary> 

* AnimalTab.Patch_ThingSelectionUtility+Pre_SelectNextColonist.Prefix
* AnimalTab.Patch_ThingSelectionUtility+Pre_SelectPreviousColonist.Prefix

</details>

#### Architect Expanded - Fences

#### Area Inclusion & Exclusion
<details>
<summary>Post</summary> 

* AreaInclusionExclusion.Patches.AreaPatches.InvertPostfix
* AreaInclusionExclusion.Patches.AreaPatches.MarkDirtyPostfix
* AreaInclusionExclusion.Patches.AreaManagerPatches.AreaManagerUpdatePostfix
* AreaInclusionExclusion.Patches.AreaManagerPatches.ExposeDataPostfix
* AreaInclusionExclusion.Patches.LoadIDsWantedBankPatches.RegisterLoadIDReadFromXmlPostfix
* AreaInclusionExclusion.Patches.GamePatches.MapRemovedPostfix
* AreaInclusionExclusion.Patches.PlayerSettingsPatches.NotifyAreaRemovedPostfix

</details>
<details>
<summary>Pre</summary> 

* AreaInclusionExclusion.Patches.AreaPatches.MarkForDrawPrefix
* AreaInclusionExclusion.Patches.AreaAllowedGUIPatches.DoAreaSelectorPrefix,
* AreaInclusionExclusion.Patches.AreaManagerPatches.NotifyEveryoneAreaRemovedPrefix
* AreaInclusionExclusion.Patches.DebugLoadIDsSavingErrorsCheckerPatches.RegisterReferencedPrefix
* AreaInclusionExclusion.Patches.PlayerSettingsPatches.AreaRestrictionSetterPrefix

</details>
<details>
<summary>Trans</summary> 

* AreaInclusionExclusion.Patches.AreaPatches.ItemPropertyGetterTranspiler
* AreaInclusionExclusion.Patches.AreaAllowedGUIPatches.DoAllowedAreaSelectorsTranspiler

</details>

#### Auto Seller
<details>
<summary>Post</summary> 

* RWAutoSell.MergePatcher.MergeAllowedTradeableMatching,

</details>

#### Auto-Cut Blight
<details>
<summary>Post</summary> 

* AnotherRimworldMod.Plant_CropBlighted.Postfix

</details>

## B

#### Better Infestations 1.2
<details>
<summary>Post</summary> 

* BetterInfestations.Patches+Patch_FactionGenerator_GenerateFactionsIntoWorld.Postfix,
* BetterInfestations.Patches+Patch_Pawn_HealthTracker_PreApplyDamage.Postfix

</details>
<details>
<summary>Pre</summary> 

* BetterInfestations.Patches+Patch_HiveUtility_AnyHivePreventsClaiming.Prefix
* BetterInfestations.Patches+Patch_InfestationCellFinder_DebugDraw.Prefix
* BetterInfestations.Patches+Patch_InfestationCellFinder_GetScoreAt.Prefix
* BetterInfestations.Patches+Patch_InfestationCellFinder_TryFindCell.Prefix
* BetterInfestations.Patches+Patch_InspectPaneFiller_DrawInspectStringFor.Prefix
* BetterInfestations.Patches+Patch_Lord_CanExistWithoutPawns.Prefix
* BetterInfestations.Patches+Patch_PathFinder_GetBuildingCost.Prefix
* BetterInfestations.Patches+Patch_Pawn_MindState_StartFleeingBecauseOfPawnAction.Prefix
* BetterInfestations.Patches+Patch_Pawn_NativeVerbs_CheckCreateVerbProperties.Prefix
* BetterInfestations.Patches+Patch_Site_CheckAllEnemiesDefeated.Prefix
* BetterInfestations.Patches+Patch_Site_PostMapGenerate.Prefix
* BetterInfestations.Patches+Patch_Site_ShouldRemoveMapNow.Prefix

</details>

#### Better Map Sizes
<details>
<summary>Post</summary> 

* CustomMapSizes.Patch_Page_SelectStartingSite_PostOpen.Postfix

</details>
<details>
<summary>Trans</summary> 

* CustomMapSizes.HarmonyPatches.Patch_Dialog_AdvancedGameConfig_DoWindowContents.Transpiler
* CustomMapSizes.HarmonyPatches.Patch_Game_InitNewGame.Transpiler,

</details>

#### Better Message Placement (Continued)
<details>
<summary>Trans</summary> 

* Better_Message_Placement.Better_Message_Placement+HarmonyPatches+Messages_MessagesDoGUI_Patch.Transpiler

</details>

#### BetterLoading
<details>
<summary>Post</summary> 

* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Stage.InitialLoad.StageResolveDefDatabases.PostMOGT
* BetterLoading.Stage.InitialLoad.StageConstructDefs.ThreadSafeGetTypeInAnyAssembly
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostChildInit
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostEnumerateChildren
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostLRI
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Stage.InitialLoad.StageReadXML.AlternativeLoadModXml
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostChildInit
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Stage.InitialLoad.StageReadXML.OnLoadDefsComplete
* BetterLoading.Stage.InitialLoad.StageApplyPatches.PostLoadPatches,
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostChildInit
* BetterLoading.Stage.InitialLoad.StageApplyPatches.PostApplyPatch
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostChildInit
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostChildInit
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostChildInit
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostUpdateCheck
* BetterLoading.Stage.InitialLoad.StageUnifyXML.PostGetDocumentElement
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PostDefsLoaded

</details>
<details>
<summary>Pre</summary> 

* BetterLoading.Stage.InitialLoad.StageInitMods.OnActivatorCreateInstance
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Stage.InitialLoad.StageResolveDefDatabases.PreGenImplied
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Stage.InitialLoad.StageConstructDefs.PreDefFromNode
* BetterLoading.Stage.InitialLoad.StageResolveDefDatabases.PreMOGT
* BetterLoading.Utils.HarmonyPatchCancelMethod
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreChildInit
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Stage.InitialLoad.StageApplyPatches.PreApplyPatches
* BetterLoading.Stage.InitialLoad.StageUnifyXML.PreUnifyXML
* BetterLoading.Utils.HarmonyPatchCancelMethod
* BetterLoading.Stage.InitialLoad.StageRegisterDefs.PreParseProcXml,
* BetterLoading.Stage.InitialLoad.StageConstructDefs.PreParseProcXml
* BetterLoading.Stage.InitialLoad.StageRunPostLoadPreFinalizeCallbacks.PreExecToExecWhenFinished,
* BetterLoading.Stage.InitialLoad.StageRunPostFinalizeCallbacks.PreExecToExecWhenFinished
* BetterLoading.BetterLoadingMain.DisableVanillaLoadScreen
* BetterLoading.Stage.InitialLoad.StageRunPostLoadPreFinalizeCallbacks.PreUpdateCurrentSynchronousEvent,
* BetterLoading.Stage.InitialLoad.StageRunPostFinalizeCallbacks.PreUpdateCurrentSynchronousEvent
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreChildInit
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Stage.InitialLoad.StageApplyPatches.PreLoadPatches
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreChildInit
* BetterLoading.BetterLoadingMain.OnClearPlayData
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreChildInit
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreChildInit
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreChildInit
* BetterLoading.Stage.InitialLoad.StageRunStaticCctors.PreCallAll
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreUpdateCheck
* BetterLoading.Stage.InitialLoad.StageRegisterDefs.PreRegisterDef
* BetterLoading.Compat.HugsLib.StageHugsLibInit.PreDefsLoaded

</details>

#### Billy's Improved Caravan Formation (Continued)
<details>
<summary>Post</summary> 

* BillysCaravanFormation.PatchLordJob_FormAndSendCaravan_CreateGraph.Postfix

</details>

#### Blueprints

#### Brrr and Phew (Continued)

#### Build From Inventory
<details>
<summary>Post</summary> 

* Build_From_Inventory.JobTargetDrop.Postfix

</details>
<details>
<summary>Pre</summary> 

* Build_From_Inventory.Mod.EnsureInitializedInCtorPrefix
* Build_From_Inventory.NothingNearbyDummy.Prefix

</details>
<details>
<summary>Trans</summary> 

* Build_From_Inventory.UseInventory.Transpiler

</details>

## C

#### Camera+
<details>
<summary>Post</summary> 

* CameraPlus.CameraDriver_CalculateCurInputDollyVect_Patch.Postfix
* CameraPlus.Game_FinalizeInit_Patch.Postfix,
* CameraPlus.PawnRenderer_RenderPawnAt_Patch.Postfix

</details>
<details>
<summary>Pre</summary> 

* CameraPlus.CameraDriver_CurrentZoom_Patch.Prefix
* [10000]CameraPlus.GenMapUI_DrawPawnLabel_Patch.Prefix
* [10000]CameraPlus.GenMapUI_DrawThingLabel_Patch.Prefix
* CameraPlus.MoteMaker_ThrowText_Patch.Prefix
* [10000]CameraPlus.PawnRenderer_RenderPawnAt_Patch.Prefix
* [10000]CameraPlus.PawnUIOverlay_DrawPawnGUIOverlay_Patch.Prefix,
* CameraPlus.TimeControls_DoTimeControlsGUI_Patch.Prefix

</details>
<details>
<summary>Trans</summary> 

* CameraPlus.CameraDriver_ApplyPositionToGameObject_Patch.Transpiler
* CameraPlus.CameraDriver_Update_Patch.Transpiler,
* CameraPlus.CameraDriver_CurrentViewRect_Patch.Transpiler
* CameraPlus.GenMapUI_DrawThingLabel_Patch.Transpiler
* CameraPlus.PawnUIOverlay_DrawPawnGUIOverlay_Patch.Transpiler

</details>

#### CM Color Coded Mood Bar [1.1+]
<details>
<summary>Pre</summary> 

* MoodBarPatch.MoodPatch.Prefix
* MoodBarPatch.MoodPatch2.Prefix

</details>

#### Colony Manager

#### Combat Training - Forked

#### Common Sense
<details>
<summary>Post</summary> 

* CommonSense.IngredientPriority+FoodUtility_FoodOptimality.Postfix
* CommonSense.GenPlace_TryDropSpawn_NewTmp_CommonSensePatch.Postfix
* CommonSense.JobGiver_Wander_TryGiveJob_CommonSensePatch.Postfix
* CommonSense.JobGiver_GetJoy_TryGiveJob_CommonSensePatch.Postfix
* CommonSense.Need_NeedInterval_CommonSensePatch.Postfix
* CommonSense.RCellFinder_CanWanderToCell_CommonSensePatch.Postfix
* CommonSense.MealStacking+CompIngredients_CanStackWith_CommonSensePatch.Postfix
* CommonSense.RandomIngredients+ThingMaker_MakeThing_CommonSensePatch.Postfix,
* CommonSense.ThingOwnerThing_TryAdd_CommonSensePatch.Postfix
* CommonSense.ThingWithComps_ExposeData_CommonSensePatch.Postfix
* CommonSense.IngredientPriority+WorkGiver_DoBill_TryStartNewDoBillJob_CommonSensePatch.Postfix

</details>
<details>
<summary>Pre</summary> 

* CommonSense.FoodUtility_WillIngestFromInventoryNow_CommonSensePatch.Prefix
* CommonSense.ITab_Pawn_Gear_DrawThingRow_CommonSensePatch.Prefix
* CommonSense.JobDriver_DoBill_MakeNewToils_CommonSensePatch.Prefix
* CommonSense.JobDriver_PrepareToIngestToils_ToolUser_CommonSensePatch.Prefix
* CommonSense.JobDriver_SocialRelax_MakeNewToils_CommonSensePatch.Prefix
* CommonSense.PatchBadHy+JobGiver_DrinkWater_GetPriority_CommonSensePatch.Prefix
* CommonSense.CravingForOutdoors+JobGiver_GetJoy_TryGiveJob_CommonSensePatch.Prefix,
* CommonSense.PatchBadHy+JobGiver_HaveWash_GetPriority_CommonSensePatch.Prefix
* CommonSense.JoyPriority+JobGiver_PackFood_TryGiveJob_CommonSensePatch.Prefix
* CommonSense.JobGiver_UnloadYourInventory_TryGiveJob_CommonSensePatch.Prefix
* CommonSense.PatchBadHy+JobGiver_UseToilet_GetPriority_CommonSensePatch.Prefix
* CommonSense.JobGiver_Wander_TryGiveJob_CommonSensePatch.Prefix
* CommonSense.DrugPolicy+Pawn_DrugPolicyTracker_AllowedToTakeScheduledNow_CommonSensePatch.Prefix
* CommonSense.OpportunisticTasks+Pawn_JobTracker_EndCurrentJob_CommonSensePatch.Prefix,
* CommonSense.OpportunisticTasks+Pawn_JobTracker_StartJob_CommonSensePatch.Prefix,
* CommonSense.ITab_Pawn_Gear_DrawThingRow_CommonSensePatch.Prefix
* CommonSense.TextChanges+ThingFilter_SetAllowAllWhoCanMake_CommonSensePatch.Prefix
* CommonSense.TextChanges+ThingFilter_Summary_CommonSensePatch.Prefix
* CommonSense.WorkGiver_ClearSnow_Patch+WorkGiver_ClearSnow_ShouldSkip_CommonSensePatch.Prefix
* CommonSense.WorkGiver_VisitSickPawn_JobOnThing_CommonSensePatch.Prefix

</details>
<details>
<summary>Trans</summary> 

* CommonSense.RandomIngredients+GenRecipe_TryDispenseFood_CommonSensePatch.CleanIngList
* CommonSense.RandomIngredients+GenRecipe_MakeRecipeProducts_CommonSensePatch.CleanIngList,
* CommonSense.JobDriver_Goto_MoveNext_CommonSensePatch.Transpiler
* CommonSense.PutBackToBackpack+Pawn_CleanupCurrentJob_CommonSensePatch.Transpiler
* CommonSense.TextChanges+StatsReportUtility_DrawStatsReport_CommonSensePatch.Transpiler
* CommonSense.RandomIngredients+Thing_SplitOff_CommonSensePatch.CleanIngList
* CommonSense.JoyPriority+ThinkNode_Priority_GetJoy_GetPriority_CommonSensePatch.Transpiler
* CommonSense.IngredientPriority+WorkGiver_DoBill_TryFindBestBillIngredientsInSet_AllowMix_CommonSensePatch.AddSort

</details>

#### Compact Hediffs
<details>
<summary>Post</summary> 

* PeteTimesSix.CompactHediffs.HarmonyPatches.HealthCardUtility_VisibleHediffGroupsInOrder.HealthCardUtility_VisibleHediffGroupsInOrder_Postfix
* PeteTimesSix.CompactHediffs.HarmonyPatches.ITab_Pawn_Health_Patches.ITab_Pawn_Health_Patches_ctor_Postifx

</details>
<details>
<summary>Pre</summary> 

* PeteTimesSix.CompactHediffs.HarmonyPatches.HealthCardUtility_DrawHediffRow.HealthCardUtility_DrawHediffRow_DestructivePrefix

</details>
<details>
<summary>Trans</summary> 

* PeteTimesSix.CompactHediffs.HarmonyPatches.HealthCardUtility_DrawPawnHealthCard.HealthCardUtility_DrawPawnHealthCard_Transpiler

</details>


## D

#### D9 Framework
<details>
<summary>Post</summary> 

* D9Framework.NegativeFertilityPatch+NegativeFertilityPostfix.GrowthRateFactor_FertilityPostfix
* D9Framework.CompFromStuff+AddCompPostfix.MakeThingPostfix

</details>
<details>
<summary>Pre</summary> 

* D9Framework.OrbitalTradeHook+TradeableCellsPatch.Prefix
* D9Framework.DeconstructReturnFix+CalcFix.DoLeavingsForPrefix

</details>
<details>
<summary>Trans</summary> 

* D9Framework.CMFHarmonyPatch.ITab_Pawn_Gear_DrawThingRowTranspiler,
* D9Framework.CMFHarmonyPatch.MassUtility_CapacityTranspiler
* D9Framework.CMFHarmonyPatch.MassUtility_CountToPickUpUntilOverEncumberedTranspiler
* D9Framework.CMFHarmonyPatch.MassUtility_GearMassTranspiler
* D9Framework.CMFHarmonyPatch.MassUtility_InventoryMassTranspiler
* D9Framework.CMFHarmonyPatch.MassUtility_WillBeOverEncumberedAfterPickingUpTranspiler
* D9Framework.CMFHarmonyPatch.StatWorker_GetBaseValueForTranspiler
* D9Framework.CMFHarmonyPatch.StatWorker_GetExplanationUnfinalizedTranspiler

</details>

#### Drug Policy Fix (Continued)
<details>
<summary>Post</summary> 

* [0]DrugPolicyFix.MakeNewDrugPolicy_Patch.Postfix

</details>

#### Drug Response (Continued)

#### Dub's Paint Shop

#### Dubs Bad Hygiene
<details>
<summary>Post</summary> 

* DubsBadHygiene.Patches.HarmonyPatches.ForceAllowPlaceOver_Postfix
* DubsBadHygiene.Patches.HarmonyPatches.PlantGrowerCanAcceptSowNow_Postfix
* DubsBadHygiene.Patches.HarmonyPatches+Patch_InappropriateForTitle.Postfix
* DubsBadHygiene.Patches.HarmonyPatches+H_WillIngestFromInventoryNow.Postfix
* DubsBadHygiene.Patches.HarmonyPatches+Harmony_FinalizeInit.Postfix
* DubsBadHygiene.Patches.HarmonyPatches+H_MouseoverReadoutOnGUI.Postfix
* DubsBadHygiene.Patches.HarmonyPatches+Patch_WillSoonHaveBasicNeed.Postfix
* DubsBadHygiene.Patches.HarmonyPatches.TryPickupFilth_Postfix
* DubsBadHygiene.Patches.HarmonyPatches+Patch_ShouldHaveNeed.Postfix,
* DubsBadHygiene.Patches.HarmonyPatches+Patch_SetupMoveIntoNextCell.Postfix,
* DubsBadHygiene.Patches.HarmonyPatches+Harmony_QuestPart_FeedPawns.Postfix
* DubsBadHygiene.Patches.HarmonyPatches+Patch_CanWanderToCell.Postfix,
* DubsBadHygiene.Patches.HarmonyPatches.GetScore_Postfix
* DubsBadHygiene.Patches.HarmonyPatches+H_DoTerrainChangedEffects.Postfix,
* DubsBadHygiene.Patches.HarmonyPatches+Patch_Ingested.Postfix,
* DubsBadHygiene.Patches.HarmonyPatches+Harmony_ThingSetMaker_ResourcePod.Postfix,
* DubsBadHygiene.Patches.HarmonyPatches.CanRefuelThing_Postfix

</details>
<details>
<summary>Pre</summary> 

* DubsBadHygiene.Patches.HarmonyPatches+H_UpdateAllAreasLinks.Prefix
* DubsBadHygiene.Patches.HarmonyPatches.PlantGrowerTickRare_Prefix
* DubsBadHygiene.Patches.HarmonyPatches+Harmony_TrySatisfyPawnNeeds.Prefix
* DubsBadHygiene.Patches.HarmonyPatches+H_DefFromNode.Prefix
* DubsBadHygiene.Patches.HarmonyPatches.CanBuildOnTerrain_Prefix
* DubsBadHygiene.Patches.HarmonyPatches+Harmony_DropUnusedInventory.Prefix,
* DubsBadHygiene.Patches.HarmonyPatches.GridRegen_Prefix,
* DubsBadHygiene.Patches.HarmonyPatches+Harmony_ClearAllMapsAndWorld.Prefix,
* DubsBadHygiene.Patches.HarmonyPatches+Patch_PawnRenderer.Prefix,
* DubsBadHygiene.Patches.HarmonyPatches+Harmony_TerrainPostLoad.Prefix

</details>
<details>
<summary>Trans</summary> 

* DubsBadHygiene.Patches.HarmonyPatches+H_CalculateFertilityAt.Transpiler
* DubsBadHygiene.Patches.HarmonyPatches+H_MouseoverReadoutOnGUI.Transpiler,

</details>

#### Dubs Break Mod
<details>
<summary>Pre</summary> 

* DubsBreakMod.Harmony_CurrentPossibleMoodBreaks.Prefix

</details>

## E

#### Empire

#### Expanded Roofing
<details>
<summary>Post</summary> 

* ExpandedRoofing.HarmonyPatches.GameInited,
* ExpandedRoofing.HarmonyPatches.BuildingRepairedPostfix

</details>
<details>
<summary>Pre</summary> 

* ExpandedRoofing.HarmonyPatches.RoofLeavings
* ExpandedRoofing.RoofGridCellBoolGiver.RoofGridColorDetour

</details>
<details>
<summary>Trans</summary> 

* ExpandedRoofing.HarmonyPatches.TransparentRoofOutputFactorFix
* ExpandedRoofing.HarmonyPatches.FixClearBuildingArea
* ExpandedRoofing.HarmonyPatches.PlantLightingFix
* ExpandedRoofing.HarmonyPatches.ThickRoofInfestationFix
* ExpandedRoofing.FixFinishFrameBuildOrder.Transpiler
* ExpandedRoofing.RoofGridCellBoolGiver.RoofGridExtraColorDetour
* ExpandedRoofing.RoofMaintenance_Patches.SetRoofTranspiler
* ExpandedRoofing.HarmonyPatches.TransparentRoofLightingOverlayFix

</details>

<!--##########(COMMENT START) (COMMENT START) (COMMENT START) (COMMENT START)############################

## F

#### Fire Extinguisher (Continued)
#### Fire Warden (Continued)
#### Fluffy Breakdowns
#### Food Alert (Continued)

## G

#### Gimmicks (Continued)
#### Grazing Lands
#### Grouped Pawns Lists
#### Guards For Me

## H

#### HugsLib
#### Hunt for Me
#### [Humanoid Alien Races 2.0](https://steamcommunity.com/sharedfiles/filedetails/?id=839005762)
  * Post
  * Pre
  * Trans

## I

#### Ignite Everything
#### Immunities Reset (Continued)
#### Insulation (Continued)
#### Interaction Bubbles

## J

#### Jobs of Opportunity (While You're Up)

## K

## L

#### Less Arbitrary Surgery (Continued)
#### Level Up!
#### Life Support Continued [1.1][1.2]
#### Loading In Progress
#### Locks

## M

#### Meals On Wheels
#### Medical Supplements (Continued)
#### Medical System Expansion 2
#### Mod Manager
#### ModCheck (Continued)
#### ModDiff
#### More Planning
#### More Vanilla Biomes

## N

#### No Debris 1.1/1.2

## O

#### Omni Core Drill

## P

#### Parallel Power Grid (Parallel Conduits)
#### Pawn Badge Fan Fork
#### Pharmacist
#### Pick Up And Haul (Continued)
#### Power Logic
#### Power++
#### Prepare Landing
#### Prepatcher
#### [Prison Labor](https://steamcommunity.com/sharedfiles/filedetails/?id=1899474310)
  * Post
  * Pre
  * Trans
#### Project RimFactory Lite

## Q

#### Quality Of Building
#### QualityBuilder
#### Questionable Ethics Enhanced

## R

#### Raiders Never Die (Continued)
#### RenameColony
#### Reorderer
#### Replace Stuff
#### ResearchPal - Forked
#### Rimatomics
#### Rimefeller
#### RimThreaded [1.2]
#### Rimworld Search Agency (Continued)
#### Roads of the Rim (Continued)
#### RT Fuse
#### RT Solar Flare Shield
#### RWLayout

## S

#### Safely Hidden Away
#### [Save Our Ship 2](https://steamcommunity.com/sharedfiles/filedetails/?id=1909914131)
  * Post
  * Pre
#### Selectable Sculpture Graphic
#### Share The Load
#### Show Draftees Weapon
#### Simple sidearms
#### Smart Medicine
#### Smarter Construction
#### SRTS Expanded
#### Stabilize
#### Stockpile Stack Limit (Continued)
#### Stuffed Floors
#### Suppression

## T

#### [TD Enhancement Pack](https://steamcommunity.com/sharedfiles/filedetails/?id=1339135272)
  * Post
  * Pre
  * Trans
#### Thick Armor
#### Trade Ships Drop Spot

## U

#### Ugh You Got Me
#### Use Bedrolls
#### Use Minified Buildings

## V

#### Vanilla Events Expanded
#### Vanilla Expanded Framework
#### Vanilla Factions Expanded - Medieval
#### Vanilla Fishing Expanded
#### Vanilla Plants Expanded
#### Vanilla Textures Expanded

## W

#### Wearing Armor Info
#### Where's My Bed?
#### Work Tab
#### World Map Beautification Project

## X

## Y

#### Yayo's Combat 3

## Z

---
##############(COMMENT END) (COMMENT END) (COMMENT END) (COMMENT END)#################################-->
<!--##########(COMMENT START) (COMMENT START) (COMMENT START) (COMMENT START)############################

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

MOARANDROIDS.Alert_ColonistNeedsRescuing_Patch+ColonistsNeedingRescue_Patch.Listener
MOARANDROIDS.Apparel_Patch+Notify_PawnKilled_Patch.Listener
MOARANDROIDS.ApparelUtility_Patch+CanWearTogether_Patch.Listener
MOARANDROIDS.ApparelUtility_Patch+HasPartsToWear_Patch.Listener,

WhatTheHack.Harmony.ApparelUtility_HasPartsToWear.Postfix

Children.ChildrenHarmony+AreaManager_AddStartingAreas_Patch.AddStartingAreas_Post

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

Hospitality.Harmony.AddictionUtility_Patch+CanBingeOnNow.Prefix

MOARANDROIDS.Alert_NeedColonistBeds_Patch+NeedColonistBeds_Patch.Listener

Children.ChildrenHarmony+AreaAllowedGUI_DoAreaSelector_Patch.AreaAllowedGUI_Pre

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

BestMix.Patch_Bill_DoInterface.Transpiler
BestMix.Patch_BillStack_DoListing.Transpiler
BestMix.Patches.Patch_WorkGiver_DoBill.Transpiler_TryFindBestBillIngredients

---
##############(COMMENT END) (COMMENT END) (COMMENT END) (COMMENT END)#################################-->