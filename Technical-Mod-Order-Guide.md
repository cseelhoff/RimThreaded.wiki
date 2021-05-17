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

# Pre:

BetterLoading.Stage.InitialLoad.StageInitMods.OnActivatorCreateInstance

SRTS.HarmonyTest_dp.Prefix,

MapReroll.Patches.ActiveDropPod_PodOpen_Patch.RecordPodContents

AlienRace.HarmonyPatches.GenerateRandomOldAgeInjuriesPrefix

Androids.HarmonyPatches.CompatPatch_Boredom_GetReport

RimThreaded.Alert_MinorBreakRisk_Patch.GetReport
RimThreaded.AlertsReadout_Patch.AlertsReadoutUpdate
RimThreaded.AmbientSoundManager_Patch.EnsureWorldAmbientSoundCreated
RimThreaded.AttackTargetReservationManager_Patch.FirstReservationFor
RimThreaded.AttackTargetReservationManager_Patch.GetReservationsCount
RimThreaded.AttackTargetReservationManager_Patch.IsReservedBy
RimThreaded.AttackTargetReservationManager_Patch.ReleaseAllClaimedBy
RimThreaded.AttackTargetReservationManager_Patch.ReleaseAllForTarget
RimThreaded.AttackTargetReservationManager_Patch.ReleaseClaimedBy
RimThreaded.AttackTargetReservationManager_Patch.Reserve
RimThreaded.RimThreadedHarmony.ReplaceFieldsTranspiler
RimThreaded.AttackTargetsCache_Patch.DeregisterTarget

ProstheticNoMissingBodyParts.Patch_ApparelUtility_HasPartsToWear.Prefix

AreaInclusionExclusion.Patches.AreaPatches.MarkForDrawPrefix
AreaInclusionExclusion.Patches.AreaAllowedGUIPatches.DoAreaSelectorPrefix
AreaInclusionExclusion.Patches.AreaManagerPatches.NotifyEveryoneAreaRemovedPrefix

TD_Enhancement_Pack.AreaManager_CanMakeNewAllowed.Prefix
TD_Enhancement_Pack.NeverHomeArea.Prefix

DubsBadHygiene.Patches.HarmonyPatches+H_UpdateAllAreasLinks.Prefix

VFECore.Patch_ArmorUtility+GetPostArmorDamage.Prefix

AvoidFriendlyFire.AttackTargetFinder_BestAttackTarget_Patch.Prefix

# Post:

AlienRace.HarmonyPatches.CanBingeNowPostfix
AlienRace.HarmonyPatches.RandomHediffsToGainOnBirthdayPostfix

RoadsOfTheRim.Patch_Alert_CaravanIdle_GetExplanation.Postfix
RoadsOfTheRim.Patch_Alert_CaravanIdle_GetReport.Postfix

SimpleSidearms.intercepts.Alert_HunterLacksRangedWeapon_HuntersWithoutRangedWeapon_Postfix.HuntersWithoutRangedWeapon

TD_Enhancement_Pack.Alerts.AlertPatchNameMap_Food.Postfix
TD_Enhancement_Pack.Alerts.AlertPatchNameMap_Medicine.Postfix
TD_Enhancement_Pack.NotifyEveryoneAreaRemoved_Patch.Postfix
TD_Enhancement_Pack.TryMakeNewAllowed_Patch.Postfix
TD_Enhancement_Pack.AreaOrder.Postfix

SmartMedicine.StockUp.LowMedicineWarning.Postfix

ProjectRimFactory.Common.HarmonyPatches.Alert_NeedBatteries_NeedBatteries_Patch.Postfix

AreaInclusionExclusion.Patches.AreaPatches.InvertPostfix
AreaInclusionExclusion.Patches.AreaPatches.MarkDirtyPostfix
AreaInclusionExclusion.Patches.AreaManagerPatches.AreaManagerUpdatePostfix
AreaInclusionExclusion.Patches.AreaManagerPatches.ExposeDataPostfix

PrisonLabor.HarmonyPatches.Patches_LaborArea.AddLaborAreaPatch.Postfix

GiddyUpCore.Harmony.ArmorUtility_ApplyArmor.Postfix,
GiddyUpCore.Harmony.ArmorUtility_ApplyArmor.Postfix

# Trans:

TinyTweaks.Patch_Alert_ColonistNeedsTend+Get_NeedingColonists.Transpiler

AlienRace.HarmonyPatches.BodyReferenceTranspiler

TD_Enhancement_Pack.DoAreaSelector_Patch.Transpiler
TD_Enhancement_Pack.DoAllowedAreaSelectors_Patch.Transpiler,

AreaInclusionExclusion.Patches.AreaAllowedGUIPatches.DoAllowedAreaSelectorsTranspiler
AreaInclusionExclusion.Patches.AreaPatches.ItemPropertyGetterTranspiler

VFECore.Patch_ArmorUtility+ApplyArmor.Transpiler

VFESecurity.Patch_AttackTargetFinder+manual_BestAttackTarget.Transpiler,
VFESecurity.Patch_AttackTargetFinder+BestShootTargetFromCurrentPosition.Transpiler

ThickArmor.GetPostArmorDamage_Patch.Transpiler

RimThreaded.RimThreadedHarmony.ReplaceFieldsTranspiler
RimThreaded.RimThreadedHarmony.ReplaceFieldsTranspiler
RimThreaded.RimThreadedHarmony.ReplaceFieldsTranspiler
RimThreaded.RimThreadedHarmony.ReplaceFieldsTranspiler