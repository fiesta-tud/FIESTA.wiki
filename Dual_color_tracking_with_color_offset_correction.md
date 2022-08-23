In the usual workflow, it makes sense to:

1\. correct for Drift (see other Tutorials)

2\. create offset map: This will take the averaged position (over all
frames) of each Molecule which is visible in all channels and from there
compute the Offset Map

3\. Show Offset map (not necessary, but recommended): to validate that
the offset map is accurate

4\. Apply Offset map: This adds the Offset map to each Filament/Molecule
in the respective channel

5\. Align Channels: This transforms all Filament/Molecule points
according to their respective OffSet map. Apart from that, this function
also aligns the current frame you are viewing in FIESTA