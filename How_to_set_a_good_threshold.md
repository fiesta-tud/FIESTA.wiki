__NOTOC__FIESTA determines the initial location of objects (type and
feature) according to the threshold image that can be accessed via the
<img src="bThresholdMode.png" title="bThresholdMode.png" width="20"
alt="bThresholdMode.png" /> button. Therefore, setting a good threshold
is very important in the tracking process. Minor changes to the
threshold level will not influence the tracking results, but a bad
threshold setting could lead to false positives, separated filaments or
clustered objects. This will not only increase the tracking time, but
also create false trajectories in the feature connecting. The follow
section will demonstrate how to adjust the threshold to optimize
tracking.

## Default setting for high Signal-Noise-Ratio (SNR)

The default settings in FIESTA are set for images with a high SNR. Here
the [Threshold Mode](Configuration#Intensity "wikilink") is set to
**constant intensity** and the [Threshold
Filter](Configuration#Filter_for_thresholding "wikilink") is set on
**average before**. By using the buttons in the toolbar you can switch
between the grayscale mode
<img src="bNormalMode.png" title="bNormalMode.png" width="20"
alt="bNormalMode.png" /> and the threshold mode
<img src="bThresholdMode.png" title="bThresholdMode.png" width="20"
alt="bThresholdMode.png" />. Every time you open an image stack FIESTA
will automatically calculate an initial threshold which you can then
adjust via the sliders in the [Left
Panel](Graphical_User_Interface#Scale-bar_Panel "wikilink"). Find a good
threshold where the binary image includes all objects that are visible
in the grayscale image as seen below:

|                                                                        |                                                                |                                                                        |
|------------------------------------------------------------------------|----------------------------------------------------------------|------------------------------------------------------------------------|
| <figure>
 <img src="ThresholdTutorialNorm.jpg" title="ThresholdTutorialNorm.jpg"
 width="350" alt="ThresholdTutorialNorm.jpg" />
 <figcaption aria-hidden="true">ThresholdTutorialNorm.jpg</figcaption>
 </figure>                                                               | <figure>
                                                                          <img src="ThresholdTutorialAutomatic.jpg"
                                                                          title="ThresholdTutorialAutomatic.jpg" width="350"
                                                                          alt="ThresholdTutorialAutomatic.jpg" />
                                                                          <figcaption
                                                                          aria-hidden="true">ThresholdTutorialAutomatic.jpg</figcaption>
                                                                          </figure>                                                       | <figure>
                                                                                                                                           <img src="ThresholdTutorialGood.jpg" title="ThresholdTutorialGood.jpg"
                                                                                                                                           width="350" alt="ThresholdTutorialGood.jpg" />
                                                                                                                                           <figcaption aria-hidden="true">ThresholdTutorialGood.jpg</figcaption>
                                                                                                                                           </figure>                                                               |
| Grayscale Image                                                        | Initial Threshold Image                                        | Adjusted Threshold Image                                               |

*Note that the area of an object in the threshold image might define
whether a single-molecule or filament will be tracked. Check the
[Threshold Area](Configuration#Area "wikilink") setting in the
[Configuration](Configuration "wikilink")*

If you set the threshold too high FIESTA might miss objects or cut
filaments, which will result in false trajectories. If you set the
threshold too low FIESTA might create false positives (depending on the
noise) or create false filament clusters. Here, single molecules with an
threshold area above the [Area Threshold](Configuration#Area "wikilink")
will be tracked as filaments.

|                                                                        |                                                                      |
|------------------------------------------------------------------------|----------------------------------------------------------------------|
| <figure>
 <img src="ThresholdTutorialHigh.jpg" title="ThresholdTutorialHigh.jpg"
 width="350" alt="ThresholdTutorialHigh.jpg" />
 <figcaption aria-hidden="true">ThresholdTutorialHigh.jpg</figcaption>
 </figure>                                                               | <figure>
                                                                          <img src="ThresholdTutorialLow.jpg" title="ThresholdTutorialLow.jpg"
                                                                          width="350" alt="ThresholdTutorialLow.jpg" />
                                                                          <figcaption aria-hidden="true">ThresholdTutorialLow.jpg</figcaption>
                                                                          </figure>                                                             |
| Threshold level too high                                               | Threshold level too low                                              |

## Adjusting for photobleaching

In many experiments that use organic fluorophores photobleaching is a
big issue. Even for densely labeled filaments the emission intensity
will decline during imaging. When choosing the **constant intensity**
for the [Threshold Mode](Configuration#Intensity "wikilink") the
threshold might be good at the beginning of the image sequence but might
fail to find objects at the end. Therefore, switching to **relative
intensity** in the [Configuration](Configuration#Intensity "wikilink")
will adopted for this photobleaching. Here, the threshold value for the
individual frames will be calculated in relation to the mean intensity
of the whole image:

|                                                                    |                                                                                                      |                                                                          |
|--------------------------------------------------------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Beginning                                                          | Middle                                                                                               | End                                                                      |
| <figure>
 <img src="ThresholdTutorialNormBegin.jpg"
 title="ThresholdTutorialNormBegin.jpg" width="350"
 alt="ThresholdTutorialNormBegin.jpg" />
 <figcaption
 aria-hidden="true">ThresholdTutorialNormBegin.jpg</figcaption>
 </figure>                                                           | <figure>
                                                                      <img src="ThresholdTutorialNormMiddle.jpg"
                                                                      title="ThresholdTutorialNormMiddle.jpg" width="350"
                                                                      alt="ThresholdTutorialNormMiddle.jpg" />
                                                                      <figcaption
                                                                      aria-hidden="true">ThresholdTutorialNormMiddle.jpg</figcaption>
                                                                      </figure>                                                                                             | <figure>
                                                                                                                                                                             <img src="ThresholdTutorialNormEnd.jpg"
                                                                                                                                                                             title="ThresholdTutorialNormEnd.jpg" width="350"
                                                                                                                                                                             alt="ThresholdTutorialNormEnd.jpg" />
                                                                                                                                                                             <figcaption aria-hidden="true">ThresholdTutorialNormEnd.jpg</figcaption>
                                                                                                                                                                             </figure>                                                                 |
|                                                                    | Grayscale Images                                                                                     |                                                                          |
| <figure>
 <img src="ThresholdTutorialConstantBegin.jpg"
 title="ThresholdTutorialConstantBegin.jpg" width="350"
 alt="ThresholdTutorialConstantBegin.jpg" />
 <figcaption
 aria-hidden="true">ThresholdTutorialConstantBegin.jpg</figcaption>
 </figure>                                                           | <figure>
                                                                      <img src="ThresholdTutorialConstantMiddle.jpg"
                                                                      title="ThresholdTutorialConstantMiddle.jpg" width="350"
                                                                      alt="ThresholdTutorialConstantMiddle.jpg" />
                                                                      <figcaption
                                                                      aria-hidden="true">ThresholdTutorialConstantMiddle.jpg</figcaption>
                                                                      </figure>                                                                                             | <figure>
                                                                                                                                                                             <img src="ThresholdTutorialConstantEnd.jpg"
                                                                                                                                                                             title="ThresholdTutorialConstantEnd.jpg" width="350"
                                                                                                                                                                             alt="ThresholdTutorialConstantEnd.jpg" />
                                                                                                                                                                             <figcaption
                                                                                                                                                                             aria-hidden="true">ThresholdTutorialConstantEnd.jpg</figcaption>
                                                                                                                                                                             </figure>                                                                 |
|                                                                    | Threshold Images: [Threshold Mode](Configuration#Intensity "wikilink") set to **constant intensity** |                                                                          |
| <figure>
 <img src="ThresholdTutorialRelativeBegin.jpg"
 title="ThresholdTutorialRelativeBegin.jpg" width="350"
 alt="ThresholdTutorialRelativeBegin.jpg" />
 <figcaption
 aria-hidden="true">ThresholdTutorialRelativeBegin.jpg</figcaption>
 </figure>                                                           | <figure>
                                                                      <img src="ThresholdTutorialRelativeMiddle.jpg"
                                                                      title="ThresholdTutorialRelativeMiddle.jpg" width="350"
                                                                      alt="ThresholdTutorialRelativeMiddle.jpg" />
                                                                      <figcaption
                                                                      aria-hidden="true">ThresholdTutorialRelativeMiddle.jpg</figcaption>
                                                                      </figure>                                                                                             | <figure>
                                                                                                                                                                             <img src="ThresholdTutorialRelativeEnd.jpg"
                                                                                                                                                                             title="ThresholdTutorialRelativeEnd.jpg" width="350"
                                                                                                                                                                             alt="ThresholdTutorialRelativeEnd.jpg" />
                                                                                                                                                                             <figcaption
                                                                                                                                                                             aria-hidden="true">ThresholdTutorialRelativeEnd.jpg</figcaption>
                                                                                                                                                                             </figure>                                                                 |
|                                                                    | Threshold Images: [Threshold Mode](Configuration#Intensity "wikilink") set to **relative intensity** |                                                                          |

## Threshold Filter

For experiments that have a low Signal-to-Noise-Ration (SNR) we
implemented filters that are applied to the threshold image to filter
out noise or connect broken filaments. Even though these filters are
especially efficient for low SNR, the default [Threshold
Filter](Configuration#Filter_for_thresholding "wikilink") setting for
tracking is set to **average before**. The following images compare the
three different filter for low SNR images (simulated filaments):

|                                                                 |                                                                                      |                                                                                                |                                                                                              |
|-----------------------------------------------------------------|--------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------|
| <figure>
 <img src="ThresholdTutorialFilterNorm.jpg"
 title="ThresholdTutorialFilterNorm.jpg" width="350"
 alt="ThresholdTutorialFilterNorm.jpg" />
 <figcaption
 aria-hidden="true">ThresholdTutorialFilterNorm.jpg</figcaption>
 </figure>                                                        | <figure>
                                                                   <img src="ThresholdTutorialFilterNone.jpg"
                                                                   title="ThresholdTutorialFilterNone.jpg" width="350"
                                                                   alt="ThresholdTutorialFilterNone.jpg" />
                                                                   <figcaption
                                                                   aria-hidden="true">ThresholdTutorialFilterNone.jpg</figcaption>
                                                                   </figure>                                                                             | <figure>
                                                                                                                                                          <img src="ThresholdTutorialFilterAverage.jpg"
                                                                                                                                                          title="ThresholdTutorialFilterAverage.jpg" width="350"
                                                                                                                                                          alt="ThresholdTutorialFilterAverage.jpg" />
                                                                                                                                                          <figcaption
                                                                                                                                                          aria-hidden="true">ThresholdTutorialFilterAverage.jpg</figcaption>
                                                                                                                                                          </figure>                                                                                       | <figure>
                                                                                                                                                                                                                                                           <img src="ThresholdTutorialFilterSmooth.jpg"
                                                                                                                                                                                                                                                           title="ThresholdTutorialFilterSmooth.jpg" width="350"
                                                                                                                                                                                                                                                           alt="ThresholdTutorialFilterSmooth.jpg" />
                                                                                                                                                                                                                                                           <figcaption
                                                                                                                                                                                                                                                           aria-hidden="true">ThresholdTutorialFilterSmooth.jpg</figcaption>
                                                                                                                                                                                                                                                           </figure>                                                                                     |
| Grayscale Image                                                 | [Threshold Filter](Configuration#Filter_for_thresholding "wikilink") set to **none** | [Threshold Filter](Configuration#Filter_for_thresholding "wikilink") set to **average before** | [Threshold Filter](Configuration#Filter_for_thresholding "wikilink") set to **smooth after** |

*Note that the filter is only applied to the the threshold image and
does not change the actual image data.*

## Threshold for objects of different intensities

Some experiments require bright probes (e.g. fluorescent microspheres)
for drift or color offset correction. These probes are likely much
brighter than the actual objects of interest to increase their
localization precision and minimizing their effect on the tracking
error. Here, problems for setting a good threshold arise. We recommend
setting a global threshold for the bright probes and then using regions
to either track only the objects of interest or disregard regions with
bright probes. This will reduce the analysis time and prevent false
positives:

|                                                                        |                                                                          |                                                                            |
|------------------------------------------------------------------------|--------------------------------------------------------------------------|----------------------------------------------------------------------------|
| <figure>
 <img src="ThresholdTutorialDualIntensityNorm.jpg"
 title="ThresholdTutorialDualIntensityNorm.jpg" width="350"
 alt="ThresholdTutorialDualIntensityNorm.jpg" />
 <figcaption
 aria-hidden="true">ThresholdTutorialDualIntensityNorm.jpg</figcaption>
 </figure>                                                               | <figure>
                                                                          <img src="ThresholdTutorialDualIntensityGlobal.jpg"
                                                                          title="ThresholdTutorialDualIntensityGlobal.jpg" width="350"
                                                                          alt="ThresholdTutorialDualIntensityGlobal.jpg" />
                                                                          <figcaption
                                                                          aria-hidden="true">ThresholdTutorialDualIntensityGlobal.jpg</figcaption>
                                                                          </figure>                                                                 | <figure>
                                                                                                                                                     <img src="ThresholdTutorialDualIntensityRegional.jpg"
                                                                                                                                                     title="ThresholdTutorialDualIntensityRegional.jpg" width="350"
                                                                                                                                                     alt="ThresholdTutorialDualIntensityRegional.jpg" />
                                                                                                                                                     <figcaption
                                                                                                                                                     aria-hidden="true">ThresholdTutorialDualIntensityRegional.jpg</figcaption>
                                                                                                                                                     </figure>                                                                   |
| Grayscale Image                                                        | Global Threshold Image for bright probes                                 | Threshold Image for regions                                                |

*Note that all objects outside of the regions are removed from the
threshold image during image analysis.*