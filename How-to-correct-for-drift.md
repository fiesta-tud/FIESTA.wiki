Drift can be determined for by tracking static, point-like objects,
where around 5 objects are recommended to accurately be able to
determine the drift. For each channel, drift has to be determined
separately.

The correction procedure is as follows:

1. Track static objects
2. Load the tracks, select them
3. Set selected objects as "Drift Control" (this overrides previous
Drift Controls, if given). You can also "Set Drift Control" by
right-clicking the selected molecules, which has the same effect.
![](Set_drift_control.jpg "Set_drift_control.jpg") 
4. Tick the control
box "Subtract Drift". This will correct every track for drift. You can
also correct drift for single tracks if you open their corresponding
data window. In this example, the shown molecule was the only drift
control, hence the molecule's corrected position does not change over
time any more.
![](Subtract_drift.jpg "Subtract_drift.jpg")

Behind the scenes, drift correction sets a flag in the corresponding
matlab structure.