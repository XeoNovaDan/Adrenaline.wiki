For examples of adrenaline hediffs, see the XML for [Adrenaline Rush](https://github.com/XeoNovaDan/Adrenaline/blob/master/1.0/Defs/HediffDefs/Hediffs_Global_Misc.xml#L4L166) ([C# Source](https://github.com/XeoNovaDan/Adrenaline/blob/master/Source/Adrenaline/Hediffs/Hediff_AdrenalineRush.cs)) and [Adrenaline Crash](https://github.com/XeoNovaDan/Adrenaline/blob/master/1.0/Defs/HediffDefs/Hediffs_Global_Misc.xml#L168L257) ([C# Source](https://github.com/XeoNovaDan/Adrenaline/blob/master/Source/Adrenaline/Hediffs/Hediff_AdrenalineCrash.cs)).

## Adrenaline Rush
When a pawn perceives any threats or feels pain from attacks, the game will try to add an Adrenaline Rush hediff to that pawn (if one exists for the pawn in question), with the hediff to be added being defined in ``ExtendedRaceProperties`` ([more info on that here](https://github.com/XeoNovaDan/Adrenaline/wiki/Customising-A-Pawn's-Adrenaline-Characteristics)).

What a pawn perceives as a threat depends on its intelligence: Animals only perceive other pawns as threats, but ToolUsers and Humanlikes can also perceive turrets as threats. Similarly, the 'significance' of a threat is determined differently, where threat significance determines what severity the adrenaline rush hediff goes to, how quickly the severity increases and how slowly it drops off.

Animals perceive threat significance based on other pawns' body sizes and wounds compared to their own; ToolUsers and Humanlikes base threat significance on the ``combatPower`` ratings for pawns as well as wounds and life stage's ``bodySizeFactor``, and a fraction of the baseline market value for turrets. A threat that a pawn considers as 'equal' to themselves has a threat significance of 1.

An adrenaline rush hediff *must* have ``Adrenaline.Hediff_AdrenalineRush`` as its ``hediffClass``, or a class that inherits from it.

Here is some copy-paste-adaptable XML that forms the basis of an adrenaline rush HediffDef:

```xml
<HediffDef>
    <defName>YourAdrenalineRushHediff</defName>
    <label>adrenaline rush hediff</label>
    <hediffClass>Adrenaline.Hediff_AdrenalineRush</hediffClass>
    <defaultLabelColor>(1, 0.2, 0.2)</defaultLabelColor>
    <initialSeverity>0</initialSeverity>
    <maxSeverity>1</maxSeverity>
    <stages>
        <!-- ... -->
    </stages>
    <modExtensions>
        <li Class="Adrenaline.HediffDefExtension">
            <adrenalineRush>
                <!-- Using Adrenaline Rush's numbers here for reference -->
                <targetSeverityPerTotalThreatSignificance>0.65</targetSeverityPerTotalThreatSignificance>
                <targetSeverityPerRecentPainFelt>1.7</targetSeverityPerRecentPainFelt>
                <baseSeverityGainPerDay>28.8</baseSeverityGainPerDay> <!-- 1.2 per hour -->
                <severityGainFactorOffsetPerRecentPainFelt>4.5</severityGainFactorOffsetPerRecentPainFelt>
                <baseSeverityLossPerDay>40.8</baseSeverityLossPerDay> <!-- 1.7 per hour -->
            </adrenalineRush>
            <!-- This can also be applied to adrenaline crashes if you want to do so -->
            <stages>
                <li>
                    <meleeDamageFactor>1</meleeDamageFactor>
                </li>
            </stages>
        </li>
    </modExtensions>
</HediffDef>
```

**targetSeverityPerTotalThreatSignificance:** Determines what severity the adrenaline rush hediff will target over time, based on the total perceived significance of a threat by a pawn. The baseline target severity is this value multiplied by the total threat significance when total threat significance is less than or equal to 1, or this value multiplied by the square root of total threat significance when it is greater than 1.

**targetSeverityPerRecentPainFelt:** The ``TargetSeverity`` of the adrenaline rush hediff will be increased by this value multiplied by how much pain a pawn has felt within the past half of an ingame hour (1250 ticks, or ~22 seconds).

**baseSeverityGainPerDay:** The baseline amount of severity that the adrenaline rush hediff will gain per ingame day.

**severityGainFactorOffsetPerRecentPainFelt:** The multiplier applied to ``baseSeverityGainPerDay`` when determining the final severity gain per day is increased by this value multiplied by how much pain the pawn has felt within the past half of an ingame hour.

**baseSeverityLossPerDay:** When a pawn's adrenaline rush hediff's severity is greater than its target severity, this is the baseline rate at which severity will drop in order to fall back to its target severity.

**stages:** You can use the stages within ``HediffDefExtension`` to define extra effects for each stage of any hediff - though for now this only allows for melee damage multipliers. It is important that the number of ``li`` tags within ``HediffDefExtension.stages`` matches the number of ``li`` tags within the actual HediffDef stages, even if there is nothing between the tags.

## Adrenaline Crash
Generally as soon as a pawn gets as an adrenaline rush hediff, the game will also immediately try to give them an adrenaline crash hediff (if one exists for the pawn in question). If a pawn doesn't have an adrenaline rush hediff, they can't have an adrenaline crash hediff either.

Due to the mostly immediate nature of how the game gives a pawn an adrenaline crash hediff, it is advisable to make the first stage include ``initialHidden`` and have it be asymptomatic. This is ultimately your call though.

An adrenaline rush hediff *must* have ``Adrenaline.Hediff_AdrenalineCrash`` as its ``hediffClass``, or a class that inherits from it.

Here is some copy-paste-adaptable XML that forms the basis of an adrenaline crash HediffDef:

```xml
<HediffDef>
    <defName>YourAdrenalineCrashHediff</defName>
    <label>adrenaline crash hediff</label>
    <hediffClass>Adrenaline.Hediff_AdrenalineCrash</hediffClass>
    <defaultLabelColor>(0.6, 0.4, 0.4)</defaultLabelColor>
    <initialSeverity>0</initialSeverity>
    <maxSeverity>1</maxSeverity>
    <stages>
        <!-- ... -->
    </stages>
    <modExtensions>
        <li Class="Adrenaline.HediffDefExtension">
            <adrenalineCrash>
                <!-- Using Adrenaline Crash's numbers here for reference -->
                <targetSeverityGainPerAdrenalineRushHediffSeverityPerHour>0.5</targetSeverityGainPerAdrenalineRushHediffSeverityPerHourr>
                <severityGainDelay>2500</severityGainDelay>
                <baseSeverityGainPerDay>3</baseSeverityGainPerDay>
                <baseTicksAtPeakSeverityBeforeSeverityLoss>20000</baseTicksAtPeakSeverityBeforeSeverityLoss>
                <baseSeverityLossPerDay>0.7</baseSeverityLossPerDay>
            </adrenalineCrash>
        </li>
    </modExtensions>
</HediffDef>
```

**targetSeverityGainPerAdrenalineRushHediffSeverityPerHour:** Determines the target severity of the adrenaline crash hediff. Target severity for adrenaline crashes is cumulative, and is based on the severity of the pawn's accompanying adrenaline rush hediff multiplied by this value (e.g. if this value is 0.5 and the pawn's adrenaline rush hediff's severity is 0.6, the target severity will increase by 0.3 per ingame hour).

**severityGainDelay:** The delay in ticks before the hediff's severity starts to increase after being added.

**baseSeverityGainPerDay:** Determines the rate at which the adrenaline crash hediff's severity increases.

**baseTicksAtPeakSeverityBeforeSeverityLoss:** Determines how long the adrenaline crash stays at peak severity before dropping in severity. The final peak severity duration is this value multiplied by the peak severity. An ingame day has 60000 ticks for reference

**baseSeverityLossPerDay:** Determines the rate at which the adrenaline crash hediff's severity decreases.