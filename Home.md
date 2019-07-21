**For animal/alien race modders:**  
In order for custom pawns to be able to gain adrenaline, they must have a HediffGiverSetDef that includes a hediffGiver with ``Class="Adrenaline.HediffGiver_Adrenaline"``. By default, the only HediffGiverSetDef that has the required hediffGiver is ``OrganicStandard``, so only races that include that HediffGiverSetDef in ``hediffGiverSets`` within ``race`` will be able to naturally gain adrenaline without any additional patching.

This mod also adds a DefModExtension called ``ExtendedRaceProperties`` which can be used to modify the rates at which certain pawn types gain and lose adrenaline. If you want to integrate an Adrenaline patch into your mod, you can copy-paste the following XML patch and adapt it as you need to:

```xml
<Operation Class="PatchOperationFindMod">
    <mods>
        <li>[XND] Adrenaline!</li>
    </mods>
    <match Class="PatchOperationAddModExtension">
        <xpath>/Defs/ThingDef[defName="YourRaceDef"]</xpath>
        <value>
            <li Class="Adrenaline.ExtendedRaceProperties">
                <adrenalineRushHediff>Adrenaline</adrenalineRushHediff>
                <adrenalineCrashHediff>AdrenalineCrash</adrenalineCrashHediff>
                <adrenalineGainFactorNatural>1</adrenalineGainFactorNatural>
                <adrenalineGainFactorArtificial>1</adrenalineGainFactorArtificial>
                <adrenalineLossFactor>1</adrenalineLossFactor>
            </li>
        </value>
    </match>
</Operation>
```

**adrenalineRushHediff:** When a pawn gets an adrenaline rush, they gain a hediff with this HediffDef. Do note that if you're making a custom adrenaline rush hediff, it *must* have the ``Adrenaline.Hediff_AdrenalineRush`` hediffClass, or a class that extends it.

**adrenalineCrashHediff:** When a pawn gets an adrenaline crash, they gain a hediff with this HediffDef. Alternatively, you can make this empty and the pawn will never get an adrenaline crash. Do note that if you're making a custom adrenaline crash hediff, it *must* have the ``Adrenaline.Hediff_AdrenalineCrash`` hediffClass, or a class that extends it.

**adrenalineGainFactorNatural:** When a pawn gains adrenaline either over time or whenever they take damage, the amount of severity the adrenalineRushHediff gains is multiplied by this value.

**adrenalineGainFactorArtificial:** When adrenaline is injected into a pawn, the amount of severity the adrenalineRushHediff gains is multiplied by this value.

**adrenalineLossFactor:** When a pawn loses adrenaline over time, the amount of adrenaline lost is multiplied by this value