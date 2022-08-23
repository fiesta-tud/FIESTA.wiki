The configuration window is used to set all options. It may be opened
via the Options menu \> Configuration or directly by pressing the button
"Check configuration" at the bottom of the right panel. This page
explains every setting can be defined in the configuration window.

## General Options

### Stack Options

#### Pixel size

Enter the size of the pixels of the image in nm. This information is
used to convert spatial data gained from the image into real lengths.

#### Time difference

This option is only present, when multilayer TIFFs have been loaded and
is used to specify the time difference between two consecutive layers in
the image for later analysis.

#### First/Last Frame

This option may be used to restrict the tracking to a certain sequence
of frames. The minimum length of such a sequence is 5 frames, because
otherwise connecting the gained objects is not possible. If single
frames should be evaluated, the appropriate function may be found in the
Edit menu.

#### Activate FIESTA tracking server

Check the box to activate the option to send Stacks to a FIESTA tracking
server for automatic multi-core processing. Please
[contact](Contact_Information "wikilink") Felix Ruhnow on how to set up
the FIESTA tracking server. The option will activate an additional field
to input the computer name of the FIESTA server. Check beforehand if you
have access to the server, otherwise you will get an error message once
you apply the new configuration.

### Tracking

Depending on the tracking task it might be useful to tell the program
which objects it should find. The six checkboxes in the Tracking section
are used to accomplish this. The user may choose whether he wants to
find only molecules (point-like objects) or only microtubules (elongated
objects) and where the searching should take place. If no boxes are
checked both types considered. If the data is not analyzed in
red-green-mode, only the first column is of interest, otherwise
different settings for the red and green region may be specified.

### Threshold

#### Area

The Area Threshold is used to distinguish molecules from microtubules,
if the program has to find both types in the same region. The
distinction is done in the black-and-white image where regions with an
area lower than the given one in this option are considered to be
molecules. The setting is ignored if either only molecules or only
microtubules are requested.

#### Intensity

The three intensity options specify how the threshold image is created:

<table>
<tbody>
<tr class="odd">
<td><p><strong>method</strong><br />
</p></td>
<td><p><strong>description</strong><br />
</p></td>
</tr>
<tr class="even">
<td><p>constant intensity<br />
</p></td>
<td><p>The user defines an absolute threshold value to create a binary
image. Every pixel above the threshold will be set to "1" (white), every
other pixel to"0" (black).<br />
</p></td>
</tr>
<tr class="odd">
<td><p>relative intensity<br />
</p></td>
<td><p>The user defines a percentage value to create a binary image. The
threshold value for every frame is than calculated by multiplying the
mean value of the image by that percentage value. This can correct the
thresholding for photobleaching.<br />
</p></td>
</tr>
<tr class="even">
<td><p>variable intensity<br />
</p></td>
<td><p>An automated algorithm using edge-detection is uesd to create a
binary image. No details may be specified to influence the result and
the algorithm may fail if objects of different intensity are present in
the image.<br />
</p></td>
</tr>
</tbody>
</table>

#### Height

This value defines a minimum amplitude of an object. Results where the
amplitude of the model is lower than the height value multiplied with
the standard deviation of background are disregarded.

#### Fit (CoD)

CoD is an abbreviation for Coefficient of Determination which is one way
of determining the goodness of a fit. It is also known as R2 is
statistical analysis. The CoD-Value is normalized to the interval
\[-1,1\], where 1 denotes a perfect fit. The CoD-threshold set in this
part of the config is used to determine which objects do not match well
with the applied model and are therefore disregarded. Using this option
the user may specify how strict the algorithm is. Especially when the
signal-to-noise ratio of the data is bad, lowering the CoD-threshold may
be an option to gain results anyways.

#### FWHM (Estimate)

FWHM is an abbreviation for Full width at half maximum which is one way
of describing the width of objects. It is used at several points of the
program to find the objects with the right width in the image. The input
has to be in nm. If the objects under the microscope have been very
small (compared to the used wavelength) the resulting image is dominated
by the Point spread function (PSF) and the FWHM is approximately half of
the wavelength of the detected light. In any other case the value may be
determined using a quick line scan using the provided tools of FIESTA.

#### Border Margin

The value defines a border in the current stack where objects will not
be evaluated. If an object in the threshold image reaches the border it
will be disregarded.

### Filter for thresholding

This options lets you choose a filter to improve the threshold image,
especially for low-signal-to-noise ratios. The filter is only temporally
applied to the image and the original image values are used for the
fitting process.

<table>
<tbody>
<tr class="odd">
<td><p><strong>filter</strong><br />
</p></td>
<td><p><strong>description</strong><br />
</p></td>
</tr>
<tr class="even">
<td><p>none<br />
</p></td>
<td><p>No filter is applied.<br />
</p></td>
</tr>
<tr class="odd">
<td><p>average before<br />
</p></td>
<td><p>Before the grayscale image is converted to the binary image, the
intensity values are averaged with a kernel (3x3 pixels).<br />
</p></td>
</tr>
<tr class="even">
<td><p>smooth after<br />
</p></td>
<td><p>After the the conversion to the binary image, a morphological
opening (erosion followed by dilation) followed by a morphological
closing (dilation followed by erosion) is applied to the binary
image.<br />
</p></td>
</tr>
</tbody>
</table>



## Tracking Options

These tracking options can be set individually for molecules and
filaments (access via the panel):

### Connecting

#### Maximum Velocity

This value defines the maximum velocity objects may have. If the value
is too low, some tracks are not connected, because the jump of the
object is too high. On the other hand, if the value is too high,
objects, that do not belong to each other, may be connected.

#### Verfication Steps

The value sets the number of cycles to detect all possible trajectories
when connecting objects into tracks. For further detail check
*Chetverikov and Verestói, Feature point tracking for incomplete
trajectories (1999).*

#### Weights

This panel specifies the weights for different properties of objects the
connecting algorithm uses to determine if two objects in consecutive
frames are the same. Depending on the data it might be useful to vary
the focus, if the program tends to connect wrong objects.

#### Use Intensity (only molecules)

This option activates the connecting weights for the intensity of the
molecules. Similar intensities of molecules will be preferred when a
track is connected. Be careful with blinking objects, this could lead to
wrong tracks.

#### Disregard filaments at the edge of the field of view (only filaments)

If this option is activated all filaments with a centerline that reaches
the border margin on either side will be disregarded.

### Tracks

#### Minimum Length

This values denotes the minimum requested number of frames of a track.
If less consecutive frames are found, the track is disregarded. Increase
this option, if a lot small tracks are found, which are no objects.

#### Maximum Break

This value denotes the maximum number of consecutively missing frames in
a track. If more frames are missing two tracks a generated. These might
be merged manually afterward. Increase this value, if there are a lot
small gaps in the path of an object. Decrease the value, if tracks are
found, that connect different objects with large jumps.

#### Maximum Angle

This angle denotes the maximum angle between two trajectories in order
to merge them in the connecting step.

### Model (only molecules)

This drop-down menu is only visible in the Molecules tab and holds two
options to influence the tracking of such point-like particles. The
first input field determines the maximum number of functions that the
program overlays in one region of the black-and-white image. Decreasing
this option may help, if too many peaks are found in certain part. On
the other hand close-lying peaks may not be resolved, if the value is
too low.

The second option determines the used model, that is applied to gain
parameters of molecules. There are two different kinds, which refer to
different situations:

<table>
<tbody>
<tr class="odd">
<td><p><strong>model</strong><br />
</p></td>
<td><p><strong>description</strong><br />
</p></td>
</tr>
<tr class="even">
<td><p>symmetric 2D-Gaussian<br />
</p></td>
<td><p>This is the standard model for most peaks. It is the theoretical,
ideal result for very small, point-like objects and may be used in most
of the cases.<br />
</p></td>
</tr>
<tr class="odd">
<td><p>stretched 2D-Gaussian<br />
</p></td>
<td><p>This model is just a little bit modified in the way, that the
shape is not required to be fully rotational symmetric around the
center, but may form an ellipse. That might be useful for inhomogeneous
illuminated parts of the image where the peak does not look very
symmetric.<br />
</p></td>
</tr>
<tr class="even">
<td><p>symmetric 2D-Gaussian with Gaussian ring<br />
</p></td>
<td><p>This model has been adpated from Toprak et al.
(<em>Toprak,E.,H.Balci,.,P.R.Selvin,Three-dimensionalparticle tracking
via bifocal imaging (2007)</em>) and can be used for tracking defocused
singe molecules and particles.<br />
</p></td>
</tr>
</tbody>
</table>



### Reference Point (only filaments)

This box is only visible in the Microtubule tab and specifies which
point on the contour of the microtubule is used as a reference for
connecting. The center of a microtubule is located at half the length on
the contour, whereas the other two are located at the two end points. It
is completely random, which side of the microtubule is the start point,
but the orientation will not change over time. If one wants to have the
point in direction of movement as a reference point, two connecting
processes have to be launched via the reconnect option with different
reference points set. After loading the data one has to choose for each
microtubule individually, which track should be used.



### Experimental Options (only filaments)

These options are highly experimental and should only be used with
caution! Please verify the results by comparing it with other methods.

#### Correct for focus drift

If this option is checked the reference point of the filament tips is
changed from the border between 2D Gaussian and the Gaussian wall to the
extrapolated point on the centerline where the intensity declined by 50%
compared to amplitude of the Gaussian wall (1/2 FWHM).

#### Track especially curved filaments

If this option is activated the fit box size can be reduced manually
from 8$\sigma$ (100%) to 2$\sigma$ (25%). This will increase the number
of fitted segments along the contour of the filament.