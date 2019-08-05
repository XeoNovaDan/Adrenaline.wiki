In order for custom pawns to be able to gain adrenaline, they must have a HediffGiverSetDef that includes a hediffGiver with ``Class="Adrenaline.HediffGiver_Adrenaline"``. By default, the only HediffGiverSetDef that has the required hediffGiver is ``OrganicStandard``, so only races that include that HediffGiverSetDef in ``hediffGiverSets`` within ``race`` will be able to naturally gain adrenaline without any additional patching.

[C# Source for HediffGiver_Adrenaline](https://github.com/XeoNovaDan/Adrenaline/blob/master/Source/Adrenaline/HediffGiver_Adrenaline.cs)

## ExtendedRaceProperties
This mod also adds a DefModExtension called ``ExtendedRaceProperties`` which can be used to set the rates at which certain pawn types gain and lose adrenaline. Don't worry if a pawn's ThingDef doesn't have ``ExtendedRaceProperties`` though, since the game will use a set of default values instead if that's the case. If you want to integrate an Adrenaline patch into your mod, you can copy-paste the following XML patch and adapt it as you need to:

```xml
<Operation Class="PatchOperationFindMod">
    <mods>
        <li>[XND] Adrenaline!</li>
    </mods>
    <match Class="PatchOperationAddModExtension">
        <xpath>/Defs/ThingDef[defName="YourRaceDef"]</xpath>
        <value>
            <!-- These are the default values that the game would normally use -->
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

**adrenalineRushHediff:** When a pawn gets an adrenaline rush, they gain a hediff with this HediffDef. Alternatively, you can make this empty (e.g. ``<adrenalineRushHediff/>``) and the pawn will never get an adrenaline rush. Do note that if you're making a custom adrenaline rush hediff, it *must* have the ``Adrenaline.Hediff_AdrenalineRush`` hediffClass, or a class that extends it.

**adrenalineCrashHediff:** When a pawn gets an adrenaline crash, they gain a hediff with this HediffDef. Alternatively, you can make this empty (e.g. ``<adrenalineCrashHediff/>``) and the pawn will never get an adrenaline crash. Do note that if you're making a custom adrenaline crash hediff, it *must* have the ``Adrenaline.Hediff_AdrenalineCrash`` hediffClass, or a class that extends it.

**adrenalineGainFactorNatural:** When a pawn gains adrenaline either over time or whenever they take damage, the amount of severity the adrenalineRushHediff gains is multiplied by this value.

**adrenalineGainFactorArtificial:** When adrenaline is injected into a pawn, the amount of severity the adrenalineRushHediff gains is multiplied by this value.

**adrenalineLossFactor:** When a pawn loses adrenaline over time, the amount of adrenaline lost is multiplied by this value

## CompAdrenalineTracker
While a pawn has an adrenaline rush, the game will continuously add the severity gain factor of that adrenaline rush hediff to a ``CompAdrenalineTracker`` that the pawn has, with the value being stored as ``adrenalineProduced``. This also gets continuously subtracted from when the pawn doesn't have an adrenaline rush hediff. This affects the pawn's 'Adrenaline production' stat.

With ``CompProperties_AdrenalineTracker``, you can define how high the game will allow the ``adrenalineProduced`` to get before the pawn stops naturally producing adrenaline. Just like with ``ExtendedRaceProperties``, if a pawn's ThingDef doesn't have ``CompProperties_AdrenalineTracker``, the game will use a set of default values instead.

To define ``CompProperties_AdrenalineTracker``, you can copy-paste the following XML patch and adapt it as you need to:
```xml
<Operation Class="PatchOperationFindMod">
    <mods>
        <li>[XND] Adrenaline!</li>
    </mods>
    <match Class="PatchOperationSequence">
        <success>Always</success>
        <operations>

            <!-- Add comps to the Race's ThingDef if it hasn't been added already -->
            <li Class="PatchOperationSequence">
                <success>Always</success>
                <operations>
                    <li Class="PatchOperationTest">
                        <xpath>/Defs/ThingDef[defName="YourRaceDef"]/comps</xpath>
                        <success>Invert</success>
                    </li>
                    <li Class="PatchOperationAdd">
                        <xpath>/Defs/ThingDef[defName="YourRaceDef"]</xpath>
                        <value>
                            <comps/>
                        </value>
                    </li>
                </operations>
            </li>

            <!-- Add CompProperties -->
            <li Class="PatchOperationAdd">
                <xpath>/Defs/ThingDef[defName="YourRaceDef"]/comps</xpath>
                <value>
                    <!-- These are the default values that the game would normally use -->
                    <comps>
                        <li Class="Adrenaline.CompProperties_AdrenalineTracker">
                            <adrenalineProductionCapacity>10000</adrenalineProductionCapacity>
                            <adrenalineProductionRecoveryPerDay>6400</adrenalineProductionRecoveryPerDay>
                        </li>
                    </comps>
                </value>
            </li>

        </operations>
    </match>
</Operation>

        
```

**adrenalineProductionCapacity:** How high the ``adrenalineProduced`` can go before the pawn stops naturally producing adrenaline.

**adrenalineProductionRecoveryPerDay:** When a pawn doesn't have an adrenaline rush hediff, the ``adrenalineProduced`` will fall by this amount per ingame day.

[C# Source for CompAdrenalineTracker](https://github.com/XeoNovaDan/Adrenaline/blob/master/Source/Adrenaline/CompAdrenalineTracker.cs)