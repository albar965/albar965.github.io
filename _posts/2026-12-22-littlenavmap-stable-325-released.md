---
layout: post
title:  Little Navmap 3.2.5 released
date:   2026-12-22 12:00 +0100
categories: release
release-version: 3.2.5
---

<!-- ==================== DO NOT EDIT POST DATE AFTER RELASE ==================== -->

## Direct Download

### Windows

[**► Little Navmap Windows 64-bit Installer - preferred for Windows** - LittleNavmap-win64-3.2.5-Install - Exe](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-win64-3.2.5-Install.exe)<br/>
[► Little Navmap Windows 64-bit Zip - can run in portable mode - LittleNavmap-win64-3.2.5 - Zip](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-win64-3.2.5.zip)

[► Little Navconnect Windows 32-bit Zip - required to connect to FSX or P3D - LittleNavconnect-win32-3.0.17 - Zip](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavconnect-win32-3.0.17.zip)

### macOS

[**► Little Navmap Apple macOS - Universal Binary for Intel and Silicon** - LittleNavmap-macOS-3.2.5 - Zip](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-macOS-3.2.5.zip)

### Linux

[**► Little Navmap Linux - 64 bit, Ubuntu 26.04** - LittleNavmap-linux-ubuntu-26.04-3.2.5.tar.xz](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-linux-ubuntu-26.04-3.2.5.tar.xz)<br/>
[**► Little Navmap Linux Debian Installation Package - 64 bit, Ubuntu 26.04** - LittleNavmap-linux-ubuntu-26.04-3.2.5-1_amd64.deb](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-linux-ubuntu-26.04-3.2.5-1_amd64.deb)

[► Little Navmap Linux - 64 bit, Ubuntu 24.04 - LittleNavmap-linux-ubuntu-24.04-3.2.5.tar.xz](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-linux-ubuntu-24.04-3.2.5.tar.xz)<br/>
[► Little Navmap Linux Debian Installation Package - 64 bit, Ubuntu 24.04 - LittleNavmap-linux-ubuntu-24.04-3.2.5-1_amd64.deb](https://github.com/albar965/littlenavmap/releases/download/v3.2.5/LittleNavmap-linux-ubuntu-24.04-3.2.5-1_amd64.deb)

**[► Alternative Download Locations](https://albar965.github.io/downloads.html).**
Look into sub-folders for beta, development or release candidates.

<p style="color: #c00000; background: rgba(250, 220, 220, 0.5); font-size: 1em;">
  <b>
    <a style="color: #a00000;" href="https://albar965.github.io/littlenavmap-faq.html#windows-download">► Read here if you have problems downloading Little Navmap for Windows</a><br>
    <a style="color: #a00000;" href="https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/INSTALLATION.html#macos">► See here if you have problems running Little Navmap on macOS</a>
  </b>
</p>


## Notes

**This is a stable release of Little Navmap which fixes several bugs and adds improvements as well
as new features.**

**Little Navmap is now based on Qt 6.12.1 library, which means that a new foundation is used. This
port was needed to solve problems and adapt to new operating system features. Note that tshe slow
shutdown of the recent beta versions was fixed.**

**Compared to Version 3.0.18, the menu layout and settings pages have been partially modified,
refined, and restructured to ensure a more logical arrangement. See below in the sections
`User Interface` and `Options` for more information. Use the search function in the options dialog
window on the top left if you cannot find a setting.**

**Editing of features on the map has been improved and simplified. See section `Markers and Userpoints`
below.**

**Also update Little Navconnect and Little Xpconnect if you're using one of these.**

**Look at
[Frequently asked Questions - The program is slow or the map stutters](https://albar965.github.io/littlenavmap-faq.html#slow)
if you see performance issues when moving the map.**

**macOS:** Little Navmap is now built into a universal binary containing Intel and Arm architectures.
Rosetta is not needed anymore to run Little Navmap or Little Navconnect.

**macOS:** Keep in mind that you have to **clear the quarantine flag** when updating Little Xpconnect. See
[Little Navmap - User Manual - Clearing the Quarantine Flag on macOS](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/XPCONNECT.html#clearing-the-quarantine-flag-on-macos).

**FSX or Prepar3D:** You have to download and install the 32-bit version of Little Navconnect
[LittleNavconnect-win32-3.0.17 - Zip](https://github.com/albar965/littlenavmap/releases/download/v3.2.1.beta/LittleNavconnect-win32-3.0.17.zip)
and connect through it to FSX or Prepar3D. See the file `README.txt` included in `LittleNavconnect-win32-3.0.17.zip`.

## The Little Navmap Handbook

**[Flying Low: The Little Navmap Handbook - Updated for Little Navmap 3.2 Versions](https://flying-low.net/product/littlenavmap/)**

Master Your Flight Planning: The Comprehensive Illustrated Guide to Little Navmap by Dave Britzius: 570+ Pages – Version 1.2

## Changes from 3.0.18 to 3.2.5

### User Manual

Updated chapters:

* [Options](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/OPTIONS.html)
* [Elevation Profile](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/PROFILE.html)
* [Markers](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/MAPMARKER.html)
* [Map Drag and Drop Edit Mode](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/MAPFPEDIT.html)
* [Departure and Destination Runway](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/CUSTOMPROCEDURE.html)

### User Interface

* Little Navmap now enters a safe mode when pressing `Ctrl` on startup. Use this to disable any
  features in that you think might cause problems when loading.
* Most dialog windows now have scroll bars similar to the options dialog. Enlarge a window if it is
  too small and keep in mind that you probably have to scroll down to see all content of a dialog
  window. This fixes issues with dialogs having off-screen buttons on low resolution displays or
  when using a high user interface scale factor.
* Added automatic style change for dark or light system styles in menu `Window` -> `Style`.
  The default `Select automatically` uses system colors while `Fusion` uses its own light colors.
  Style `Dark` did not change.
* Little Navmap now comes with a timezone database that is used to show time zones and
  countries for airports in information, tooltips and the status bar.
* Time zone and country are now shown in the status bar while hovering the map.
* Corrected and reorganized time display in status bar.
* Added configuration options for status bar. Individual fields and the status bar can now be
  hidden in the context menu. Four different time display options can be selected.
* Added small hints and help texts in status bar and other tooltips. These can be disabled in
  options on page `Display and Text` by deselecting
  `Add hints to tooltips and show tooltips for links`.
* Using black (★) and white (☆) star to indicate star rating for airports to avoid the sometimes
  confusing dashes.
* Links are now underlined throughout the application to make them easier to recognize.
* All table views for flight plan, search and logbook stats are reset. Adjust the tables by
  resizing and dragging the columns in the header as needed.
* Changed flight plan and other editing actions. Changed shortcut from `Return` to `Ctrl+E` to edit
  flight plan waypoints, userpoints and logbook entries in tables.
* The shortcut `Return` is now consistent across all tables and shows items on the map
  and in the information window.
* Double click a table cell in the remarks column in the flight plan table to edit it inline.
* Links like `Remove highlights` in information are now grayed out (disabled) if no highlights are
  present.
* Added information tooltips for airports and departure parking in the flight plan header and
  the procedure search tab links. Hover the mouse over one of the blue underlined links to
  see airport or parking information.
* Adjusted keyboard modifiers for macOS and fixed tooltips to indicate `Ctrl` or `Command`.
* Now adding an `A` to the window title bar to indicate the recommended automatic navdata selection.
* Shortcut behavior has changed: pressing a function key a second time closes the active dock again.
  Example: pressing F4 shows the search dock window, activates the airport search tab and focuses
  the topmost input field. Pressing F4 again closes the dock window. [#1314](https://github.com/albar965/littlenavmap/issues/1314)
* Changed shortcuts for more logic: `Ctrl+Alt+A` is now menu `View` -> `Airports` -> `Show Airports`
  and `Ctrl+Alt+H` is now menu `Map` -> `Map Follows User Aircraft`.
* Added startup messages to splash screen to indicate progress.
* Changelog now opens the Github release page when a version change is detected.
* Improvements for tooltips. Fixed misplaced information, wrong line breaks and more. Reduced
  tooltip size and added help hints.
* Updated Brazilian Portuguese translation by Ricardo.
* Updated Italian translation by Flavio.
* Added Russian translation by Victor and Spanish translation by José.
* Other improvements to menus, tooltips and display.

### Options

* The option dialog window no longer blocks the main application. This means that you can move it
  aside and test your changes immediately. The button `Close` in options will ask to apply changes
  if there are any. Option changes which require a restart are detected and Little Navmap will ask
  for a restart when applying changes.
* Added `Map Display Scaling` on options page `Map Display` to change the scale of all features,
  labels and symbols. This helps to avoid issues with high density displays and allows you to change
  the map scale independently from the operating system scales.
* A separate map scale for web display can be found in options on page `Web Server`. This can help if
  you use the web server with a browser on high density displays while running Little Navmap on a
  normal display.
* Added option for enhanced accuracy for scenery and procedure developers on options page `Units`.
  This shows more decimal places for measurement lines, flight plan lines and range rings. [#1249](https://github.com/albar965/littlenavmap/issues/1249)
* Added line width setting for MORA grid in options on page `Map Display Features`.
* Reorganized option pages for a more logical layout. Moved map theme path setting to page
  `Map Themes`. Moved `Cache and Files` options to `Advanced`, `Map Options` to
  `Map Options and Labels` and `Map Keys` to `Map Theme Keys`. Added new pages `Map Font and Scale`,
  `Elevation Profile` and `Elevation Data`. Use the search function in the options dialog window on
  the top left if you cannot find a setting.
* Moved advanced and rarely used settings for map display cache, GLOBE cache, weather addresses,
  user agent and more to options page `Advanced`.
* Added new airport display options page `Map Display Airports` including label and feature option
  tree. This has all airport display related settings on one page now.
* Added text background option for airspaces on page `Map Display Features`. [#1313](https://github.com/albar965/littlenavmap/issues/1313)
* Added text background option for taxiways and runways in airport diagram on page
  `Map Display Airports`. [#1313](https://github.com/albar965/littlenavmap/issues/1313)
* Added option for buffer radius in elevation profile on page `Elevation Profile`. This is used to
  calculate the lighter green background in the elevation profile. See section `Elevation Profile`
  below.
* Added option for separate flight plan symbol size on page `Map Flight Plan`. Flight plan and
  label symbol sizes are now combined with general airport and navaid symbol and label sizes.
* Added option to hide nearest and interpolated METAR reports from tooltips or information in
  options on page `Weather`.
* Refined texts and added more hints and other user interface improvements.

### Flight Plan

* Edit dialog window for flight plan waypoints (`Edit Flight Plan Position` and
  `Edit Flight Plan Position Remarks` from context menus) does not block application now. The
  changes are applied when closing or leaving the window.
* Flight plan waypoints are now editable by using `Alt+Click` or from the map context
  menu. `Delete+Click` deletes waypoints from the map. [#1168](https://github.com/albar965/littlenavmap/issues/1168)
* Added inline editing of remarks in flight plan table. Double click on remarks column opens the
  inline editor in the table. Leaving the edit field or pressing `Esc` saves the changes. Pressing the
  edit shortcut `Ctrl+E` opens the edit dialog window. Note that the dialog window is cleared
  for certain flight plan changes. [#1350](https://github.com/albar965/littlenavmap/issues/1350) and [#1349](https://github.com/albar965/littlenavmap/issues/1349)
* Changed editing of multiexport configuration. The table can now select cells instead of rows.
  Functions `Reset ...` and `Edit ...` are now based on the selected cell. Press the edit shortcut
  `Ctrl+E` or double click a cell to edit a path or pattern inline.
* Added CSV flight plan export format to multi export, menu `File` -> `Export Flight Plan to Other Formats`
  and the flight plan table context menu under `More` -> `Export Flight Plan as CSV`. This saves all
  information independent of column order and visibility in the flight plan table. Copying the
  table to the clipboard still uses the old behavior and omits hidden columns. [#1345](https://github.com/albar965/littlenavmap/issues/1345)
* Added a dedicated SimBrief export dialog window with flight plan summary, optional airline and
  flight number fields, and clipboard export. Thanks to Justin [6639835](https://github.com/6639835) for
  the change.
* Added real local time indication in aircraft progress tab. Real local time can be shown for
  destination, top of climb, top of descent and the next waypoint. The display is off by default.
  Enable it in menu `Tools` -> `Aircraft Progress Display Options` or the configuration button in the
  progress tab.
* Route string description can now match userpoints besides normal navaids. Reading and writing a
  description now considers userpoints of type `DME`, `NDB`, `Radio Range`, `TACAN`, `VORDME`,
  `VORTAC`, `VOR`, `VRP` and `Waypoint`. Added option `Read and Write Userpoints` in sub-menu
  `More`. [#1288](https://github.com/albar965/littlenavmap/issues/1288)
* Reworked context menus for flight plan departure and destination related actions. Removed
  `Select Runway ...` menu items. Runways can now be selected in a dialog window after picking an
  airport using `Select Airport ... as Departure ...` or `Select Airport ... as Destination ...`.
  This will include extra waypoints for departure and approach guidance. Do not mistake this with the
  departure parking position.
* The runway selection dialog now always shows the airport which can be used to clear a departure
  runway, approach runway or procedures. The option `Do not Show again` in runway selection dialog
  can be used to skip the dialog window. Departure or approach runways can still be selected
  from the map context menu after assigning a departure or arrival airport.
* Adapted download for for North American Tracks to new URL and JSON format changed by the FAA.
* Added parameter `AIRCRAFTTYPE` to flight plan file name pattern which can be changed in options
  on page `Files`. The `AIRCRAFTTYPE` keyword is replaced with the ICAO type designator like `B738`
  for aircraft in the filename pattern. Click `Full pattern` in options on page `File` to
  select a file pattern containing all flight plan parameters.
* Added automatic saving for aircraft trail. The time interval can be changed in options on page
  `Files`. [#1366](https://github.com/albar965/littlenavmap/issues/1366)
* Fixed loading of GFP flight plans. Now detecting procedures and runways. Resolving airports from
  user waypoint saved formats now.
* Export `GTNXi with user defined waypoints.gfp` now also saves departure and destination as
  coordinates now.
* Reduced waypoint name to 7 characters for MSFS to avoid the magenta line not showing up. Now
  omitting region and airport from userpoints in MSFS export.
* Fixed issue where procedures were wrongly found for helipads. Example: WN70 selected accidentally
  procedures from KOLM. Now excluding helipads and closed airports when trying to match airports
  between simulator and navdata.
* Fixed airport missing procedures for UBBQ where reference points in simulator and navdata are
  far away.
* Cleanup in context menu: added sub menus `Files` and `More` to flight plan table and moved less
  used menu items to it.

### Aircraft Performance

* A saved performance collection is now continued, even if Little Navmap is restarted. Once a
  session is finished, it won't be changed when doing a new flight, even after changing the
  aircraft or restarting Little Navmap. The performance collection session has to be
  reset manually to start the collection.
* The fuel counter in the tab `Fuel Report` now stops after touchdown when state `Finished` has
  been reached, and keeps its value, even when restarting Little Navmap.
* Updated broken link to ICAO aircraft designator search in the dialog window
  `Edit Aircraft Performance`. [#1311](https://github.com/albar965/littlenavmap/issues/1311)
* Now adding navdata and simulator metadata to header in LNMPERF files.
* Fixed problem where performance files containing extra elements were not loaded.

### Map

See also section `Options` above for new map display related settings.

* Added new simpler drag and drop mode. This mode also replaces the flight plan drag and drop mode
  but covers markers and userpoints too. Enable this in menu `Map` -> `Map Drag and Drop Edit Mode`
  or on the toolbar. This mode allows to move flight plan waypoints, flight plan legs, most markers
  and all userpoints. Drag and drop means now: keep the mouse button pressed while moving a feature
  and release the button to place it. See also section `Markers and Userpoints` below.
* Improved drawing of taxiway labels. [#1290](https://github.com/albar965/littlenavmap/issues/1290)
* Added maximum runway length slider to drop down menu in airport toolbar filter to limit display
  to smaller airports.
* Runway ends now have a hotspot which allows to select the ends as start position similar to parking
  spots. Right-click on the small black and white circle. The ends now also show a tooltip with runway
  information.
* Now using DME location instead of LOC location for distance related procedure legs. Thanks to
  Justin [6639835](https://github.com/6639835) for the change.
* Added display for waypoint names on lower zoom levels.
* Using long name `Danger` for airspaces now where needed. [#1312](https://github.com/albar965/littlenavmap/issues/1312)
* Changed drawing of regions for touch screen map mode and removed crosses. Removed option
  `Screen Areas Marks` from options page `Map Options and Labels`.
* The number of visible user aircraft trail points is now reset to 5000. You can adjust the value on
  options page `Map Aircraft Trail`, if needed but keep in mind that bigger values can make the
  map movement stuttery.
* Fixed turn rendering when the previous procedure leg has no drawable distance, such as a
  zero-length IF leg, and the current leg has an explicit turn direction indicator. The change is
  limited to procedure legs where the previous leg cannot provide a valid inbound course for the turn
  calculation. Thanks to Justin [6639835](https://github.com/6639835) for the change.
* VOR, NDB and waypoints are now filled white for better visibility. This is enabled per default
  and can be disabled in options on page `Map Display Features` below
  `Navaids, VOR, NDB, Waypoints and more` by deselecting `Fill Symbol`.
* Added `Delete+Click` or `Ctrl+Alt+Shift+Click` for marker, flight plan waypoint and userpoint
  deletion. See chapter `Markers and Userpoints` below for details.
* Added map overlay showing help for map actions to aid new users. You can hide this by
  right-clicking on it and select `Hide` from the context menu or unlock it to move it around on
  the map. Enable it again in the map context menu in sub-menu `Map Overlays`.
* Added map overlay configuration options to menu `Tools`.
* Moved menus for map overlays from menu `Window` to `Map` and to the map context menu.
* A cross mouse cursor indicates moveable features now. A pointing hand mouse cursor
  indicates editable or removable features. This depends if `Map Drag and Drop Edit Mode` is
  enabled or not. See more below in section `Markers and Userpoints`.
* Better display of short measurement lines across the anti-meridian. [#1381](https://github.com/albar965/littlenavmap/issues/1381)
* More map display improvements and performance optmizations.

### Map Themes

* CARTO maps now require an API key which can be requested at
  [CARTO API Key](https://carto.com/basemaps/apikey/). Enter the key in the field `Carto API Key` in
  options page `Map Theme Keys` to use the three CARTO maps `CARTO Dark Matter`,
  `CARTO Positron` and the new `CARTO Voyager`. Note that all included CARTO maps use the same API key.
* Added free stock map themes `OpenStreetMap German` and `OpenStreetMap French`. These provide a
  better display of names by using Latin synonyms in some regions of the world and do not need an
  API key or an account.
* Added user indication `(user)` to map theme name in menus to indicate a user installed map theme.
* Now showing a description for map themes including the path in tooltips in menu and toolbar
  drop down button menu.
* Now limiting maximum parallel connections for map tile downloads to two to avoid server overload.
  This avoids Little Navmap from being blocked by map providers like OpenStreetMap or OpenTopoMap.

### Elevation Profile

* Display options for the elevation profile are reset back to defaults. Right-click into the
  profile and adjust as needed in the context menu. More settings can be found in options on page
  `Elevation Profile` and `Map Flight Plan`.
* Added elevation display for the area surrounding the flight plan using a light green color.
  This shows the maximum elevation within a buffer area around the plan. The buffer radius can be
  changed in options on page `Elevation Profile`. The dark green area shows the elevation below
  the flight plan without buffer as before.
* Added separate font setting for elevation profile in options on page `Elevation Profile`.
* Optimizations to speed up profile calculation and increased profile accuracy.

### Weather

See also section `Options` above for related settings.

* X-Plane: Fixed wrong UTC time and timezone calculation resulting in wrong time and date in
  progress tab. [#1125](https://github.com/albar965/littlenavmap/issues/1125)
* Fixed METAR parser and date correction which could result in wrong date in some cases.

### Search

* Restore the last search parameters in airport, navaid, procedure, userpoint now set to off to
  avoid confusion of new users. Enable this again on option page `Startup and Updates`, if needed.
* Added drop down lists storing the search history to airport and navaid search ident
  fields. Click the down arrow to see the list. Right-click into the search input field to delete
  the current entry or to clear the whole history from the context menu. [#1335](https://github.com/albar965/littlenavmap/issues/1335)
* Added full CSV export for all search result tables. You can save a CSV file from the search
  result table context menu in the sub-menu `More`. `Export Search Results as CSV` exports the whole
  dataset after filtering using all columns independently of selection of column order.
  The function `Copy Selection as CSV` did not change and uses the same order as in the result table,
  copies only the selection, and omits collapsed columns.
* Fixed broken shortcuts in navaid search ident field. Pressing `Return` in the input opens
  the first result in the information window and shows it on the map. Pressing the key `Down`
  goes to the result list and select the first entry.
* The pattern `""` (two double quotes) can now be used to search for empty fields (`is null`) and
  `-` (minus) can be used to search for not empty fields (`is not null`).
* More corrections and fixes for update issues.

### Markers and Userpoints

The term Map Markers (previously User Features or User Markers) covers measurement lines, range
rings, traffic patterns, holdings and MSA diagrams. These are all objects which can be created,
customized and placed on the map by the user. You can save, load and delete markers from the
main menu `Markers`.

* Combined all edit and delete actions for markers and userpoints into two map context menu items
  `Edit Feature` and `Delete Feature`. The menu item label is adapted to related features.
* All markers except MSA diagrams are now editable by using `Alt+Click` or from the map context
  menu. `Delete+Click` deletes markers from the map. [#1168](https://github.com/albar965/littlenavmap/issues/1168)
* Colors can now be set or changed individually for markers when creating or editing one.
* Moving userpoints now uses the cursor center as a hotspot instead of the icon for easier placement.
* All markers like range rings or measurement lines are now saved into a XML text file
  `little_navmap.lnmmarker` in the settings folder of Little Navmap. Markers saved previously in
  `little_navmap.ini` are now imported once after updating and are then redirected to the XML file.
* Added top level menu `Markers` which allows to delete, load, append and save all markers on the
  map. A sub-menu `Recent` shows recently used files.
* You can now hide the distance search center marker (yellow cross) from the map in menu
  `View` -> `Markers` -> `Show Distance Search Center Marker`. It is re-enabled if you place
  the marker.
* The center marker for the home view (house) can be hidden from the map in menu
  `View` -> `Markers` -> `Show Home View Marker`. It is enabled again if you assign the
  home view.
* Added folder `Markers` to directory structure. Use menu `Tools` -> `Create Directory Structure`
  to add missing folders.

### Information

* Added pages `METAR & TAF` and `metar.cloud` to airport information tab.
* Removed link `AirNav.com` from airport link list since data is not global.
* Several display and formatting issues in information and map tooltips corrected.

### Web server

* Added QR code display for web server address in options on page `Web Server` and menu `Tools`.
  This opens a dialog window showing a QR code for the computer name or the IP address (select
  either one from the drop down list button). Take a photo with a smartphone or tablet to open
  the address.
* Fixed broken wind arrows in flight plan table and more on web interface when accessing it
  from macOS. [#1318](https://github.com/albar965/littlenavmap/issues/1318)

### Scenery Library

* The country field is now set for all airports based on third-party data (the included timezone
  database) when loading the scenery library of a simulator. Please note that all country names are
  listed in English. Now also correcting all misspelled country names. This is applied when
  loading scenery library data of all simulators.
* Skipping airways without name now to avoid exception in SQL script. [#1386](https://github.com/albar965/littlenavmap/issues/1386)
* Fixed issue when calculating airways using ambiguous navaids for X-Plane and other simulators.
  Example: H84 started wrongly at IM/ZM at ZMUB while the correct one is IM/ZM at ZMKD. Note that
  this does not fix all related issues. [#1332](https://github.com/albar965/littlenavmap/issues/1332)
* Corrected airport procedure display. Example: airport XZ001I/ZSQD (XP12 no Navigraph used) did
  not show procedures since Qingdao Liuting was wrongly detected. [#1337](https://github.com/albar965/littlenavmap/issues/1337)
* Now skipping the loading of all navdata and all procedures if a Navigraph update is detected in
  the scenery library of MSFS 2024. This is done by checking for folder names starting with
  `navigraph-...`. This speeds up loading significantly if an update is installed in MSFS 2024
  but requires the additional installation of the Navigraph update in Little Navmap.
* Updated navaid reference file for MSFS 2024.

### General

* Optimizations to speed up loading GLOBE elevation data. Now caching files in memory. Added cache
  size on option page `Advanced`. Increased resolution and accuracy when calculating elevation.
* Avoiding crashes now when reporting connection errors. [#1336](https://github.com/albar965/littlenavmap/issues/1336)
* Fixed several issues with application restart.

### Command Line

* Added more command line functions for user features. Added `--force` option to avoid any
  `has changed` questions. Be careful with this options since it can result in data loss.
* Added options to load GPX and marker files. Start the program with option `-h` or `--help` for
  more information.

### Internal / Development

* Changed style handling. Renamed `little_navmap_nightstyle.ini` to `little_navmap_darkstyle.ini`.
  Styles `Fusion` and `Dark` are now loaded from resources embedded in the program. You can still
  override the styles by placing a copy if the `.ini` files in the settings folder.
* Added options to load runway taxipaths and omit navaids for MSFS 2024 and 2020.
  NAVAIDS: MSFS 2024 and MSFS 2020 only - disables complete navaid loading. Will skip waypoints,
           VOR, NDB and ILS to speed up loading.
           Add `NAVAIDS` to `ExcludeBglObjectFilter` to skip navaid loading.
  TAXIWAYRUNWAY: MSFS 2024 and MSFS 2020 only - excludes or includes taxiways of type runway.
                 Remove `TAXIWAYRUNWAY` from `ExcludeBglObjectFilter` to include these.
* Cleanup in Marble library. Removed all unneeded code, astro library, plugins, QML, QtQuick and
  more.
* Fixed issues in Marble map overlays where settings were not saved.
* Added translations to Marble.
* Ported all to Qt 6.12.1.
* Updated to standard C++20 to allow compilation with Qt 6.12.
* Minimum macOS is now 11. Now building Intel and Arm architectures into a universal binary.
* Added Wayland libraries for Linux.
* Updated all used libraries like OpenSSL, Zip, SDKs and more to the latest.

**See the included `CHANGELOG.txt` or [here](https://github.com/albar965/littlenavmap/blob/v3.2.5/CHANGELOG.txt) online for a complete list across all versions.**

**All files are checked by [VirusTotal](https://www.virustotal.com).**

**Note:** There are always a one or two false positives while the majority of 60 to 70 anti-virus see no issue.
There is no need to be concerned about this.
