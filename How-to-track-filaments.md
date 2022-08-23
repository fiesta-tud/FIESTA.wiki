![](ConfigOnlyFilaments.jpg "ConfigOnlyFilaments.jpg") This tutorial
will describe on how to track filaments in FIESTA:

1.  FIESTA determines the type of object to be tracked via the [area
    threshold](Configuration#Area "wikilink") specified in the
    [configuration dialog](Configuration "wikilink"). If you only want
    to track filaments you can tell FIESTA only to look for 'filaments'
    by checking the [filament
    check-box](Configuration#Tracking "wikilink") in the general options
    of the configuration dialog. All Objects will be treated as
    filaments even if the area in the threshold image is below the [area
    threshold](Configuration#Area "wikilink"). Short filaments with
    length below the optical resolution are treated as molecules and are
    disregarded if 'filament' only option is selected.

2.  In the 'Filaments' tab of the configuration dialog you can set the
    parameters for connecting filaments. *Note: Molecules and Filaments
    have their own tab for the connecting parameters.*

3.  The [maximum velocity](Configuration#Maximum_Velocity "wikilink")
    must exceed the expected velocity of the filaments otherwise tracks
    could be split if their frame-to-frame velocity is lower than the
    [max. Velocity
    parameter](Configuration#Maximum_Velocity "wikilink").

4.  Adjust the [weights](Configuration#Weights "wikilink") for the
    connecting parameters to account for the type of motion (e.g.
    directed or diffusive). If tracked filaments cross the edge of the
    field of view, they can be disregarded by enabling the check-box
    'Disregard filaments...'. *Note: The sum of all weights has to equal
    100%.*

5.  In a post-processing step FIESTA will automatically merge tracks of
    filaments that belong together (e.g. filaments disappears for one
    frame). All tracks with a length smaller than the [Minimum
    Length](Configuration#Minimum_Length "wikilink") parameter will be
    deleted (after connecting of tracks). The [Maximum
    Break](Configuration#Maximum_Break "wikilink") specifies how long
    molecules can disappear for their two tracks (before disappearing
    and after reappearing) to be merged (densely labeled filaments do
    not blink like molecules). If two or more tracks are to be merged
    the angle between two tracks has to be smaller than the [Maximum
    Angle](Configuration#Minimum_Length "wikilink") parameter. If more
    than two tracks have to be considered FIESTA will choose the two
    tracks with the smallest angle.

6.  FIESTA can define certain reference points for filaments. The 'Start
    Point' is always the leading tip (if filament is moving) and the
    'End Point' is the trailing tip. The 'Center Point' lies on the
    centerline exactly between the 'Start' and 'End' points. All three
    reference points can be used for the connecting the filaments.
    Choosing a certain point might lead to better connecting (e.g.
    swiveling filament tips).


The standard configuration of FIESTA was optimized for filments that
move in a directed fashion with a velocity of 500-800nm/s. For your
specific experiment you will need to adjust these settings (the
configuration can be saved). Here, directed motion has several features
that can be used to connect the tracks, but depolymerizing or static
filaments might require different weights.

= Experimental options for tracking filaments =