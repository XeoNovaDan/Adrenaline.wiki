**For animal/alien race modders:**  
In order for custom pawns to be able to gain adrenaline, they must have a HediffGiverSetDef that includes a hediffGiver with the class ``Adrenaline.HediffGiver_Adrenaline``. By default, the only HediffGiverSetDef that has the required hediffGiver is ``OrganicStandard``, so only races that include that HediffGiverSetDef in ``hediffGiverSets`` within ``race`` will be able to naturally gain adrenaline without any additional patching.

This mod also adds a DefModExtension called ``ExtraRaceProperties`` which can be used to modify the rates at which certain pawn types gain and lose adrenaline. If you want to integrate an Adrenaline patch into your mod, you can copy-paste the following XML patch and adapt it as you need to:

```xml
<Operation Class="PatchOperationFindMod">
    <mods>
        <li>[XND] Adrenaline</li>
    </mods>
    <match Class="PatchOperationAddModExtension">
        <xpath>/Defs/ThingDef[defName="YourRaceDef"]</xpath>
        <value>
            <li Class="Adrenaline.ExtraRaceProperties">
                <adrenalineGainFactor>1</adrenalineGainFactor>
                <adrenalineLossFactor>1</adrenalineLossFactor>
            </li>
        </value>
    </match>
</Operation>
```

**adrenalineGainFactor:** When a pawn gains adrenaline either over time or whenever they take damage, the amount of severity the Adrenaline hediff gains is multiplied by this value. If this value is 0 or below, the pawn will not only never produce adrenaline but will also never be able to gain the ``AdrenalineJunkie`` trait.

**adrenalineLossFactor:** When a pawn loses adrenaline over time, the amount of adrenaline lost is multiplied by this value