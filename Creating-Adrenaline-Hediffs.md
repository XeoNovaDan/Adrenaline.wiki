## Adrenaline Rush
When a pawn perceives any threats or feels pain from attacks, the game will try to add an Adrenaline Rush hediff to that pawn, with the hediff to be added being defined in ``ExtendedRaceProperties`` ([more info on that here](https://github.com/XeoNovaDan/Adrenaline/wiki/Customising-A-Pawn's-Adrenaline-Characteristics)).

What a pawn perceives as a threat depends on its intelligence: Animals only perceive other pawns as threats, but ToolUsers and Humanlikes can also perceive turrets as threats. Similarly, the 'significance' of a threat is determined differently, where threat significance determines what severity the adrenaline rush hediff goes to, how quickly the severity increases and how slowly it drops off. Animals perceive threat significance based on other pawns' body sizes and wounds compared to their own; ToolUsers and Humanlikes base threat significance on the ``combatPower`` ratings for pawns as well as wounds and life stage's ``bodySizeFactor``, and a fraction of the baseline market value for turrets. A threat that a pawn considers as 'equal' to themselves has a threat significance of 1.

An adrenaline rush hediff *must* have ``Adrenaline.Hediff_AdrenalineRush`` as its ``hediffClass``, or a class that inherits from it.

Here is some boilerplate XML that forms the basis of an adrenaline rush HediffDef:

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

**targetSeverityPerTotalThreatSignificance:** Determines what severity the adrenaline rush hediff will target over time (``TargetSeverity``), based on the total perceived significance of a threat (``totalThreatSignificance``) by a pawn. The baseline target severity is this value multiplied by the ``totalThreatSignificance`` when ``totalThreatSignificance`` is less than or equal to 1, or this value multiplied by the square root of ``totalThreatSignificance`` when ``totalThreatSignificance`` is greater than 1.

**targetSeverityPerRecentPainFelt:** The ``TargetSeverity`` of the adrenaline rush hediff will be increased by this value multiplied by how much pain a pawn has felt within the past half of an ingame hour (1250 ticks, or ~22 seconds).

**baseSeverityGainPerDay:** The baseline amount of severity that the adrenaline rush hediff will gain per ingame day. This value is ultimately multiplied by the sum of the square root of the ``totalThreatSignificance`` and a value based on ``severityGainFactorOffsetPerRecentPainFelt``.

**severityGainFactorOffsetPerRecentPainFelt:** The multiplier applied to ``baseSeverityGainPerDay`` when determining the final severity gain per day is increased by this value multiplied by how much pain the pawn has felt within the past half of an ingame hour.

**baseSeverityLossPerDay:** When a pawn's adrenaline rush hediff's severity is greater than its ``TargetSeverity``, this is the baseline rate at which severity will drop in order to fall back to its ``TargetSeverity``. The final severity loss rate is this value multiplied by a value based on ``totalThreatSignificance``  and the ``severityGainFactorOffsetPerRecentPainFelt`.

## Adrenaline Crash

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
                <attainableSeverityPerAdrenalineRushHediffSeverityPerHour>0.5</attainableSeverityPerAdrenalineRushHediffSeverityPerHour>
                <baseSeverityGainPerDay>3</baseSeverityGainPerDay>
                <baseTicksAtPeakSeverityBeforeSeverityLoss>30000</baseTicksAtPeakSeverityBeforeSeverityLoss>
                <baseSeverityLossPerDay>0.5</baseSeverityLossPerDay>
            </adrenalineCrash>
        </li>
    </modExtensions>
</HediffDef>
```