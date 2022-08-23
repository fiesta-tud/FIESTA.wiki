__NOTOC__

#### [Windows(64-bit)](https://cloudstore.zih.tu-dresden.de/index.php/s/74WVl8g3LymKlcn)

#### [MacOSX](https://cloudstore.zih.tu-dresden.de/index.php/s/T2ysTWmSosmwpXU)

*requires Mac OS X 10.11.x or above*

#### [Source Code](https://cloudstore.zih.tu-dresden.de/index.php/s/SeoNnvwClqeHc9Q)

*requires MATLAB 2018a and the image processing, optimization, curve
fitting, statistics and parallel computing toolbox*



# Release Notes

## FIESTA 1.6.0

This is a major update (incl. new version numbering format). The
following list describes the major changes but not all changes are
included:

- support for multi channel analysis including better color offset and
  drift correction
- data analysis for single molecular motor proteins as described in
  [Biophysical Journal, Volume 113, Issue
  11](https://www.cell.com/biophysj/fulltext/S0006-3495(17)31036-6)
- parallel processing is used to speed up most processes (e.g. color
  offset/drift calculation, path statistics, kymograph creation) - make
  sure to activate parallel processing after starting FIESTA
- fixed FIESTA updater problems with new file hosting
- added exporting of multicolor images (more than 1 channel)
- color offset and drift correction can be applied to the Stack to
  export aligned movies (do not use for analysis!)
- more options for kymograph evaluation reference image

## FIESTA 1.05.0005

- fixed bug when saving to text files
- fixed opening ND2-files with no pixel size calibration
- included opening of ZVI-files files
- import of timestamp and pixel size for ND2/ZVI files that where
  converted with ImageJ/FIJI
- fixed dock icon for mac [additional instructions for fixing dock icon
  on
  mac](additional_instructions_for_fixing_dock_icon_on_mac "wikilink")

## FIESTA 1.05.0004

- fixed bug when compiling for MAC OS X (Open Stack/Load Tracks did not
  work)
- fixed bug in DataGui when repeatably creating new tracks

## FIESTA 1.05.0003

- fixed kymograph tracks not exactly at the right position (only
  display)
- fixed path statistics when choosing filament path later
- fixed kymograph view when switching channels or color overlay

## FIESTA 1.05.0002

- fixed bug when using velocity statistics

## FIESTA 1.05.0001

- fixed [Drift doesnt get applied for second channel (Date
  2016-05-10)](Drift_doesnt_get_applied_for_second_channel_(Date_2016-05-10) "wikilink")

## FIESTA 1.05.0000

- change data structure to better incorporate tracks in 3D - see
  [datastructure.pdf](http://www.bcube-dresden.de/fiesta/uploads/datastructure.pdf)
- improve workflow for tracking in 3D using parallax
- added option to include original fitting results (size of data files
  increases by more than 500%)
- added path statistics for 3D tracks
- improved path statistics for 2D tracks
- added new features in data gui: tags, switching channels, switching
  reference points for filament, option to add comments, info if tracks
  where color aligned
- improved plotting in data gui (with 2 plots)
- added tracking of missing frames
- added using the filament centerline for the kymogrpah [In Tools--Scan,
  it would be very useful to use a filament path (instead of hand
  drawing a path) (Date
  2016-02-23)](In_Tools--Scan,_it_would_be_very_useful_to_use_a_filament_path_(instead_of_hand_drawing_a_path)_(Date_2016-02-23) "wikilink")
- added a transparent color in multi color overlay [Make channel
  transparent (quick) (Date
  2016-01-30)](Make_channel_transparent_(quick)_(Date_2016-01-30) "wikilink")
- both ends plus center point of filament is now shown in kymograph
  [Show Filament ends in Kymographs (Date
  2016-04-28)](Show_Filament_ends_in_Kymographs_(Date_2016-04-28) "wikilink")
- kymograph tracks are now with subpixel resolution [Subpixel Kymograph
  tracks (Date
  2016-04-27)](Subpixel_Kymograph_tracks_(Date_2016-04-27) "wikilink")
- cursor info is updated for kymographs [Cursor Update for Kymographs
  (Date
  2016-01-30)](Cursor_Update_for_Kymographs_(Date_2016-01-30) "wikilink")
- filaments can be used in path statistics with filament path option
  (will be projected on the nearest filament that only has one frame)
- reading out tiffinfo now includes time information [Also get Creation
  Time from tiff-Stacks (Date
  2016-03-22)](Also_get_Creation_Time_from_tiff-Stacks_(Date_2016-03-22) "wikilink")
- fixed [Panning is not possible with the region tool (Date
  2016-04-12)](Panning_is_not_possible_with_the_region_tool_(Date_2016-04-12) "wikilink")
- fixed [Channel with less frames does not stop "tracking" (Date
  2016-02-19)](Channel_with_less_frames_does_not_stop_"tracking"_(Date_2016-02-19) "wikilink")

## FIESTA 1.04.0000

- fixed bug when tracking locally (with parallel processing)
- fixed bug with reconnecting tracks
- fixed feature connecting bug

## FIESTA 1.03.0003

- fixed bug when loading ND2-files
- fixed bug when tracking locally (without parallel processing)
- fixed filament verifying only for dynamic filament tracking

## FIESTA 1.03.0002

Extended update without a new MCR, therefore FIESTA 1.03.xxxx stays!

- added multicolor options (Open Stack Special)
- added combined thresholding for Parallax and PolTIRF
- added combining option for tracks from Parallax
- added experimental dynamic filament tracking (only local with parallel
  processing)
- added movie and kymograph export in multicolor
- added region tool for movie exporting
- added correction of Stack for drift and color offset (e.g. for movie
  exporting)
- added load/save option of Stack to MAT-file
- changed color offset map creation (automatic)
- fixed feature connection bug

## FIESTA 1.03.0001

- fixed Join Tracks
- fixed Video Exporting
- fixed minor bugs

## FIESTA 1.03.0000

- updated MCR to 2014b
- updated graphics handling, improved graphics when showing many tracks
- added parallel processing when tracking locally: [Parallel processing
  with FIESTA client (Date
  2013-05-27)](Parallel_processing_with_FIESTA_client_(Date_2013-05-27) "wikilink")
- added object counting via cluster analysis of objects (not tracks!)
- added bleaching evaluation via cluster analysis of objects
- added flow evaluation via length of comets
- added automatic alignment of filaments in the direction of moving
  molecules
- added automatic matching of offset map if one channel is present
- added objects projection maximum projection overlayed with all tracked
  objects
- fixed kymograph evaluation
- changed setting Verification Steps, if set to 0 no connecting of
  objects (e.g. for count objects/bleaching evaluation)

## FIESTA 1.02.0000

- updated MCR to 2013b - for MACs only works with OS X 10.7.x or above
- updated kymograph creation and added kymograph window in midpanel
- updated new progress dialog (former workbar) to improve performance
- added kymograph evaluation tool in statistics menu
- added tracking option for static molecules (e.g. for bleaching steps)
- added [Background Subtraction Filter for thresholding (Date
  2013-05-27)](Background_Subtraction_Filter_for_thresholding_(Date_2013-05-27) "wikilink")
- added [Drift corrected projection (maximum etc.) and kymographs (Date
  2013-05-27)](Drift_corrected_projection_(maximum_etc.)_and_kymographs_(Date_2013-05-27) "wikilink")
- added [Keep colors of other regions when deleting a region (Date
  2012-12-13)](Keep_colors_of_other_regions_when_deleting_a_region_(Date_2012-12-13) "wikilink")
- added [Navigation Buttons in Filament/Molecule Window (Date
  2012-11-27)](Navigation_Buttons_in_Filament/Molecule_Window_(Date_2012-11-27) "wikilink")
- added [Change color of several tracks at once (Date
  2012-11-27)](Change_color_of_several_tracks_at_once_(Date_2012-11-27) "wikilink")
- fixed [Load local queue (Date
  2013-05-13)](Load_local_queue_(Date_2013-05-13) "wikilink")
- fixed [Updater on MAC OS X fails (Date
  2013-09-27)](Updater_on_MAC_OS_X_fails_(Date_2013-09-27) "wikilink")

## FIESTA 1.01.0004

- updated FIESTASERVER to improve performance
- updated FiestaUpdater as preparation to update MCR to 2012b
- fixed [Export of movie: Drop-down menu for compression defective (Date
  2012-10-24)](Export_of_movie:_Drop-down_menu_for_compression_defective_(Date_2012-10-24) "wikilink")

## FIESTA 1.01.0003

- updated velocity statistics to improve data export as well as export
  of the histogram
- fixed [Error when connecting tracks
  (2012-08-20)](Error_when_connecting_tracks_(2012-08-20) "wikilink")
- fixed [On MacOS: Symbols µ and ± are not displayed correctly
  (2012-04-17)](On_MacOS:_Symbols_µ_and_±_are_not_displayed_correctly_(2012-04-17) "wikilink")
- fixed [Velocity statistics: gaussian fit does not get exported to
  matlab file
  (2012-08-28)](Velocity_statistics:_gaussian_fit_does_not_get_exported_to_matlab_file_(2012-08-28) "wikilink")
- fixed [Exporting as text file from velocity statistics gives empty
  file
  (2012-08-28)](Exporting_as_text_file_from_velocity_statistics_gives_empty_file_(2012-08-28) "wikilink")

## FIESTA 1.01.0002

- fixed [Error when connecting tracks
  (2012-08-20)](Error_when_connecting_tracks_(2012-08-20) "wikilink")

## FIESTA 1.01.0001

- changed "Merge Tracks" to "Join Tracks" Shortcut: ctrl/cmd+j
- improved feature connecting
- fixed [.png export of traces has extension .dpng
  (2012-06-05)](.png_export_of_traces_has_extension_.dpng_(2012-06-05) "wikilink")
- fixed [Exporting current view of a non-rectangular stack
  (1344x1024pixels) in full screen is not possible
  (2012-04-25)](Exporting_current_view_of_a_non-rectangular_stack_(1344x1024pixels)_in_full_screen_is_not_possible_(2012-04-25) "wikilink")
- fixed [Results of Gaussian fitting in the Average Velocity menu are
  printed over the blue bars
  (2012-04-24)](Results_of_Gaussian_fitting_in_the_Average_Velocity_menu_are_printed_over_the_blue_bars_(2012-04-24) "wikilink")
- fixed [On MacOS: The shortcut for "Merge Selection" Comand+M does not
  work
  (2012-04-24)](On_MacOS:_The_shortcut_for_"Merge_Selection"_Comand+M_does_not_work_(2012-04-24) "wikilink")
- fixed [The histogram option in the molecule window is not selectable
  (Date
  2012-04-18)](The_histogram_option_in_the_molecule_window_is_not_selectable_(Date_2012-04-18) "wikilink")
- added [Format time stamp in ms when exporting videos (Date
  2012-04-19)](Format_time_stamp_in_ms_when_exporting_videos_(Date_2012-04-19) "wikilink")

## FIESTA 1.01.0000

- updated to MATLAB 2012a, added the new MATLAB RUNTIME
- fixed crashing after error or warning dialogs on Windows
- fixed FWHM estimation fitting
- fixed detection of molecules when tracking filaments only
- fixed FiestaUpdater bug if more than one archieved version is
  available

## FIESTA 1.00.0003

- prepared compiled FIESTA versions for Windows (32bit/64bit) and OS X
  (64bit Intel)
- added FiestaUpdater in Java for compiled Windows (32bit/64bit) and OSX
  versions

## FIESTA 1.00.0002

- fixed FiestaUpdater problem when adding the folder of the FIESTA
  source to the MATLAB path
- fixed configuration text edit box for the variable height
- added option to fit linescan with Gaussian to get the FWHM estimate
  (use context menu)

## FIESTA 1.00.0001

- updated the Gaussian models to comply with the formulas in the
  supporting material of the publication
- automatic start tip and end tip definition: start=leading,
  end=trailing
- replaced 'Open MetaMorph Stack' and 'Open Multilayer-Tiff' with one
  function: 'Open Stack' (Choose the file format in the dropbox of the
  'open file' dialog)

## FIESTA 1.00.0000

- removed IP restrictions upon publication of the algorithm in the
  [Biophysical Journal, Volume 100, Issue
  11](http://www.cell.com/biophysj/fulltext/S0006-3495%2811%2900467-X)
- changed Average Speed GUI to Velocity Statistics and added different
  methods to calculate the average velocity
- added an option to decrease the size of the fit box to improve
  tracking of curved filaments