![](images/ConfigOnlyMolecules.jpg "ConfigOnlyMolecules.jpg") This tutorial
will describe on how to track molecules or particles in FIESTA:

1.  FIESTA determines the type of object to be tracked via the [area
    threshold](Configuration#Area "wikilink") specified in the
    [configuration dialog](Configuration "wikilink"). If you only want
    to track single molecules or particles you can tell FIESTA only to
    look for 'molecules' by checking the [molecule
    check-box](Configuration#Tracking "wikilink") in the general options
    of the configuration dialog. All Objects will be treated as
    molecules (or cluster of molecules) even if the area in the
    threshold image exceeds the [area
    threshold](Configuration#Area "wikilink").

2.  In the 'Molecules' tab of the configuration dialog you can set the
    parameters for connecting molecules. *Note: Filaments have their own
    tab for the connecting parameters.*

3.  The [maximum velocity](Configuration#Maximum_Velocity "wikilink")
    must exceed the expected velocity of the molecules otherwise tracks
    could be split if their frame-to-frame velocity is higher than the
    [max. Velocity
    parameter](Configuration#Maximum_Velocity "wikilink").

4.  Adjust the [weights](Configuration#Weights "wikilink") for the
    connecting parameters to account for the type of motion (e.g.
    directed or diffusive). The
    [weights](Configuration#Weights "wikilink") only apply if two or
    more molecules/tracks can be connected (within the limits of the
    maximum velocity). When using stable probes that do not blink you
    can [enable the intensity
    weights](Configuration#Use_Intensity_.28only_molecules.29 "wikilink")
    for improved connecting. *Note: The sum of all weights has to equal
    100%.*

5.  In a post-processing step FIESTA will automatically merge tracks of
    molecules that belong together (e.g. molecule disappears for one
    frame). All tracks with a length smaller than the [Minimum
    Length](Configuration#Minimum_Length "wikilink") parameter will be
    deleted (after connecting of tracks). The [Maximum
    Break](Configuration#Maximum_Break "wikilink") specifies how long
    molecules can disappear for their two tracks (before disappearing
    and after reappearing) to be merged. If two or more tracks are to be
    merged the angle between two tracks has to be smaller than the
    [Maximum Angle](Configuration#Minimum_Length "wikilink") parameter.
    If more than two tracks have to be considered FIESTA will choose the
    two tracks with the smallest angle.

6.  When tracking clusters of molecules more than one molecule can be
    present within one patch of the threshold image. FIESTA will only
    look for a certain number of image maxima (specified by [Maximum
    Number of
    functions](Configuration#Model_.28only_molecules.29 "wikilink"))
    within one patch. The molecules will then be fitted by a sum of
    two-dimensional Gaussian functions.

7.  FIESTA can track molecules using different [Gaussian based
    models](How_to_track_single_particles_or_molecules#Models_for_tracking_single_molecules_and_particles "wikilink").
    With the
    [drop-down-menu](Configuration#Model_.28only_molecules.29 "wikilink")
    you can choose which model to apply to the data: symmetric
    two-dimensional Gaussian, stretched two-dimensional Gaussian and
    symmetric two-dimensional Gaussian with additional Gaussian Ring.
    The next section will compare models and suggest models for certain
    applications.


The standard configuration of FIESTA was optimized for molecules that
move in a directed fashion with a velocity of 500-800nm/s (molecules are
able to cross each other). For your specific experiment you will need to
adjust these settings (the configuration can be saved). Here, directed
motion has several features that can be used to connect the tracks, but
for tracking diffusing molecules features like direction or speed might
not be meaningful. Therefore, diffusing particles should be tracked with
100% Position weights and Maximum Angle of 180º.

= Models for tracking single molecules and particles =

|                                    |                                    |                                       |
|------------------------------------|------------------------------------|---------------------------------------|
| ![](SymGauss.jpg "SymGauss.jpg")   | ![](StrGauss.jpg "StrGauss.jpg")   | ![](RingGauss.jpg "RingGauss.jpg")    |
| Symmetric two-dimensional Gaussian | Stretched two-dimensional Gaussian | Symmetric Gaussian with Gaussian Ring |


FIESTA offers three different models to tracking single molecules and
particles. You can choose the model in the Configuration dialog and
FIESTA will display the function as well as the model in a surface plot
(like the three images above). For normal high-precision tracking of
molecules and particles below the optical resolution the symmetric
two-dimensional Gaussian function yields the best results. Therefore,
this model is selected as the standard model for molecules.

The stretched two-dimensional Gaussian is a generalization of the
two-dimensional Gaussian with a different width along the major and
minor axis with an additional angle between the major axis and the
x-axis. This model should be used if some aberrations occur during the
magnification process, especially if non-symmetric lens are introduced
in the beam path (e.g. three-dimensional tracking).

The last model was adapted from Toprak et al. where a Ring was added to
the two-dimensional symmetric Gaussian for tracking defocused images.
Here, the radius of the ring can give information about the location of
the probe in relation to the focus plane. But the model is not only
suitable for defocused images, also probes with high signal show the
ring. Especially, in connection with scattering probes (e.g. Gold-NP)
this model seems more suitable than just the symmetric Gaussian. Note:
Because of the increasing number of parameters tracking of two probes in
close proximity might be difficult.