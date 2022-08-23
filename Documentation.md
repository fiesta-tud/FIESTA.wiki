This section extensively describes the usage of FIESTA. You can help to
improve FIESTA by adding to the wiki, just log in or sign up
[here](https://www.bcube-dresden.de/fiesta/w/index.php?title=Special:UserLogin).

## What you need to know about image processing using FIESTA

## Installing FIESTA

**Windows(64bit)**

Download the FIESTA(PCWIN64).exe (64bit) and follow the instructions of
the installer.
*Note: You will need administrator rights, so Windows will ask you to
authenticate yourself to proceed with the installation.*

**MacOSX(10.11.x or above)**

Download the FIESTA(MACI64).dmg and drag the FIESTA folder to your
application folder. FIESTA must be in the Application folder for the
Updater to work!
*Note: You will need administrator rights, so MAC OSX will ask you to
authenticate yourself to proceed with the installation.*

**Source Code (DO NOT add the FIESTA folder to the MATLAB path!)**

1.  Download source code in the compressed
    [FIESTA(source).zip](https://cloudstore.zih.tu-dresden.de/index.php/s/SeoNnvwClqeHc9Q)
    archive.
2.  Extract files to folder e.g. C:\FIESTA.
3.  Start Fiesta.m using the MATLAB command Fiesta, the run button in
    the MATLAB editor or via the context menu. *Make sure that the
    current MATLAB working directory is set to the FIESTA folder.*

*This requires MATLAB 2018a and the image processing, optimization,
curve fitting and parallel computing toolbox. Whereas it might work with
different version of MATLAB, the current version of FIESTA has only been
developed and tested in MATLAB 2018a.*


## Getting started with FIESTA

1.  Start FIESTA to open the [Graphical User
    Interface](Graphical_User_Interface "wikilink").
2.  Load your image data (Data \> Open Stack).
    *Only Metamorph Stacks or multilayer TIFF files are supported.*
3.  Enter plane time difference (only for TIFF files) and pixel size in
    nm.
4.  You can adjust contrast in the normal grayscale mode
    <img src="bNormalMode.png" title="bNormalMode.png" width="20"
    alt="bNormalMode.png" /> with the sliders in the left panel.
5.  Scroll through the images in your stack with the slider on the top
    of the center panel or go to a specific image by entering the frame
    number in the textbox (top right of the center panel).
6.  Change to threshold mode
    <img src="bThresholdMode.png" title="bThresholdMode.png" width="20"
    alt="bThresholdMode.png" /> and adjust threshold via the slider in
    the left panel or enter threshold value in the textbox below the
    slider.
7.  You can verify the threshold by changing to the normal grayscale
    mode <img src="bNormalMode.png" title="bNormalMode.png" width="20"
    alt="bNormalMode.png" /> and checking if patches in the threshold
    image correspong to actual objects.
    ***Check:** [How to set a good
    threshold](How_to_set_a_good_threshold "wikilink")*
8.  *Choose regions for tracking (freehand
    <img src="bFreehandRegion.png" title="bFreehandRegion.png" width="20"
    alt="bFreehandRegion.png" /> or rectangle
    <img src="bRectRegion.png" title="bRectRegion.png" width="20"
    alt="bRectRegion.png" />). (optional)
    **Hint:** Choose regions via the mximum projection (View \> Maximum)
    in the normal mode
    <img src="bNormalMode.png" title="bNormalMode.png" width="20"
    alt="bNormalMode.png" />*
9.  Check configuration via the menu (Options \>
    [Configuration](Configuration "wikilink")) or by clicking on the
    'Check Configuration' button in the right panel.
    ***Check:** [How to find a good
    configuration](How_to_find_a_good_configuration "wikilink")*
10. Add stack to local queue with the button in the right panel.
    *The right panel will change to the 'Local Queue' tab and the file
    name will apear in the list.*
11. *Repeat steps 2 to 10 for additonal stacks. (optional)*
12. Analyse local queue by clicking the button in the right panel. All
    stacks in the Queue will now be analysed.
13. Load results of the tracking (Data \> Load Tracks).
    *The files containing the tracks are automatically placed in the
    same directory as the stacks.*



## Tutorials

- [How to set a good threshold](How_to_set_a_good_threshold "wikilink")
- [How to track single particles or
  molecules](How_to_track_single_particles_or_molecules "wikilink")
- [How to track filaments](How_to_track_filaments "wikilink")
- [How to correct for drift](How_to_correct_for_drift "wikilink")
- [Dual color tracking with color offset
  correction](Dual_color_tracking_with_color_offset_correction "wikilink")



## Description of the algorithm