For an example of an adrenaline-giving consumable, see the [Adrenaline Syringe](https://github.com/XeoNovaDan/Adrenaline/blob/master/1.0/Defs/ThingDefs_Misc/Adrenaline.xml#L4L80).

## IngestionOutcomeDoer_Adrenaline
This is functionally similar to IngestionOutcomeDoer_GiveHediff but includes code that's specifically written for giving and adjusting adrenaline rush hediffs.

**hediffDef:** The adrenaline rush hediff to be given when this thing is consumed.

**severity:** The severity of the adrenaline rush hediff is set to or increased by this amount.

**divideByBodySize:** Whether or not the amount of severity gained is divided by the consuming pawn's body size.

**adrenalineHediffDurationOffset:** The severity of the adrenaline rush hediff will be prevented from dropping for this many ticks per thing consumed.

[C# Source for IngestionOutcomeDoer_Adrenaline](https://github.com/XeoNovaDan/Adrenaline/blob/master/Source/Adrenaline/IngestionOutcomeDoer_Adrenaline.cs)

## ThingDefExtension
This allows you to define whether or not an adrenaline-giving consumable can be consumed by a pawn while they are downed, as well as the appearance of gizmo for consuming that particular thing. Gizmos are buttons that show up along the bottom of the screen when selecting anything on the map (e.g. the 'Draft' button when selecting one of your pawns).

**ingestibleWhenDowned:** Whether or not a pawn can consume this thing when they are downed.

**downedIngestGizmoLabel:** The text shown on the gizmo that shows when selecting one of your downed ToolUser or HumanLike pawns.

**downedIngestGizmoDescription:** The text shown when hovering over the gizmo.

**downedIngestGizmoTexPath:** The image shown on the gizmo.

**downedIngestGizmoNoneNearby:** The message that gets shown in the top-left corner when you try to make a pawn consume the adrenaline-giving consumable but there is none of that consumable adjacent to the downed pawn.

## Boilerplate
The following copy-paste-adaptable XML forms the basis of an adrenaline-giving consumable:

```xml
<ThingDef ParentName="MakeableDrugBase">
    <defName>YourAdrenalineConsumable</defName>
    <label>adrenaline consumable</label>
    <description>Adrenaline consumable description.</description>
    <graphicData>
        <texPath>Things/Item/Drug/YourAdrenalineConsumable</texPath>
        <graphicClass>Graphic_StackCount</graphicClass>
    </graphicData>
    <socialPropernessMatters>false</socialPropernessMatters>
    <rotatable>false</rotatable>
    <statBases>
        <WorkToMake>600</WorkToMake>
        <MarketValue>18</MarketValue>
        <Mass>0.1</Mass>
    </statBases>
    <techLevel>Industrial</techLevel>
    <ingestible>
        <foodType>Processed, Fluid</foodType>
        <baseIngestTicks>90</baseIngestTicks>
        <ingestSound>Ingest_Inject</ingestSound>
        <drugCategory>Medical</drugCategory>
        <ingestCommandString>Consume {0}</ingestCommandString>
        <ingestReportString>Consuming {0}.</ingestReportString>
        <useEatingSpeedStat>false</useEatingSpeedStat>
        <chairSearchRadius>0</chairSearchRadius>
        <outcomeDoers>
            <li Class="Adrenaline.IngestionOutcomeDoer_Adrenaline">
                <hediffDef>YourAdrenalineRushHediff</hediffDef>
                <severity>1</severity>
                <divideByBodySize>true</divideByBodySize>
                <adrenalineHediffDurationOffset>2500</adrenalineHediffDurationOffset>
            </li>
        </outcomeDoers>
    </ingestible>
    <comps>
        <li Class="CompProperties_Drug">
            <listOrder>1000</listOrder>
            <isCombatEnhancingDrug>true</isCombatEnhancingDrug>
        </li>
    </comps>
    <modExtensions>
        <li Class="Adrenaline.ThingDefExtension">
            <ingestibleWhenDowned>true</ingestibleWhenDowned>
            <downedIngestGizmoLabel>Take adrenaline</downedIngestGizmoLabel>
            <downedIngestGizmoDescription>Inject a nearby adrenaline syringe.</downedIngestGizmoDescription>
            <downedIngestGizmoTexPath>UI/Commands/Adrenaline</downedIngestGizmoTexPath>
            <downedIngestGizmoNoneNearby>There are no adrenaline syringes nearby.</downedIngestGizmoNoneNearby>
        </li>
    </modExtensions>
</ThingDef>
```
