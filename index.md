---
layout: index
title:  "Alex' Projects"
date:   2027-01-01 21:00 +0100
release-version: 3.2.5
---

<!-- VERSION_NUMBER_TODO Change release-version above. -->

**Translate this page on the fly into your language using** [Google Translate](https://translate.google.com/translate?sl=en&u=https%3A%2F%2Falbar965.github.io%2Findex.html). <small>Note that this can break download links.</small>

# Alex' Projects

## [![RSS Feed](assets/images/feed.png)](/feed.xml) News

<p>
  {% for post in site.posts limit:3 %}
    <p>
  {% if forloop.first == true %}
      <span class="bold">{{ post.date | date: "%Y-%m-%d, %H:%M" }} <a href="{{ site.baseurl }}{{ post.url }}"><span class="bold">► {{ post.title }}</span></a></span>
    {% else %}
      <p>{{ post.date | date: "%Y-%m-%d, %H:%M" }} - <a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a></p>
    {% endif %}
    </p>
  {% endfor %}
</p>

[**► News Archive**](archive.html)

## Little Navmap Downloads

<p style="color: #c00000; background: rgba(250, 220, 220, 0.5); font-size: 1em;">
  <b>
    Little Navmap is free. Ask for a refund if you have paid for it.
  </b>
</p>

<p style="color: #c00000; background: rgba(250, 220, 220, 0.5); font-size: 0.8em;">
  <b>
    Only download Little Navmap from these trusted places:<br/>
    <a style="color: #a00000;" href="https://github.com/albar965/littlenavmap/releases">► GitHub - Little Navmap Releases</a><br/>
    <a style="color: #a00000;" href="https://forums.x-plane.org/index.php?/files/file/41694-little-navmap/">► X-Plane.Org</a><br/>
    <a style="color: #a00000;" href="https://albar965.github.io/downloads.html">► Alternative Download Locations</a><br/>
    Third-party download sites are beyond my control, may offer outdated versions, and might be compromised.
  </b>
</p>

<!-- TODO >>>>>>>>>> Update with last generated header from release ============================= -->

#### Latest Stable Release - Direct Downloads

##### Windows

[**► Little Navmap Windows 64-bit Installer - preferred for Windows** - LittleNavmap-win64-{{ page.release-version }}-Install.exe](https://github.com/albar965/littlenavmap/releases/download/v{{ page.release-version }}/LittleNavmap-win64-{{ page.release-version }}-Install.exe)<br/>
[► Little Navmap Windows 64-bit Zip - can run in portable mode - LittleNavmap-win64-{{ page.release-version }}.zip](https://github.com/albar965/littlenavmap/releases/download/v{{ page.release-version }}/LittleNavmap-win64-{{ page.release-version }}.zip)

[► Little Navconnect Windows 32-bit Zip - required to connect to FSX or P3D - LittleNavconnect-win32-3.0.17.zip](https://github.com/albar965/littlenavmap/releases/download/v{{ page.release-version }}/LittleNavconnect-win32-3.0.17.zip)

##### macOS

[**► Little Navmap Apple macOS - Universal Binary for Intel and Silicon** - LittleNavmap-macOS-{{ page.release-version }}.zip](https://github.com/albar965/littlenavmap/releases/download/v{{ page.release-version }}/LittleNavmap-macOS-{{ page.release-version }}.zip)

##### Linux

[**► Little Navmap Linux - 64 bit, Ubuntu 26.04** - LittleNavmap-linux-ubuntu-26.04-{{ page.release-version }}.tar.xz](https://github.com/albar965/littlenavmap/releases/download/v{{ page.release-version }}/LittleNavmap-linux-ubuntu-26.04-{{ page.release-version }}.tar.xz)<br/>
[**► Little Navmap Linux Debian Installation Package - 64 bit, Ubuntu 26.04** - LittleNavmap-linux-ubuntu-26.04-{{ page.release-version }}-1_amd64.deb](https://github.com/albar965/littlenavmap/releases/download/v{{ page.release-version }}/LittleNavmap-linux-ubuntu-26.04-{{ page.release-version }}-1_amd64.deb)

[► Little Navmap Linux - 64 bit, Ubuntu 24.04 - LittleNavmap-linux-ubuntu-24.04-{{ page.release-version }}.tar.xz](https://github.com/albar965/littlenavmap/releases/download/v{{ page.release-version }}/LittleNavmap-linux-ubuntu-24.04-{{ page.release-version }}.tar.xz)<br/>
[► Little Navmap Linux Debian Installation Package - 64 bit, Ubuntu 24.04 - LittleNavmap-linux-ubuntu-24.04-{{ page.release-version }}-1_amd64.deb](https://github.com/albar965/littlenavmap/releases/download/v{{ page.release-version }}/LittleNavmap-linux-ubuntu-24.04-{{ page.release-version }}-1_amd64.deb)

**[► Alternative Download Locations](https://albar965.github.io/downloads.html).** Look into sub-folders for beta, development or release candidates.

<!-- TODO <<<<<<<<<< Update with last generated header from release ============================= -->

<p style="color: #c00000; background: rgba(250, 220, 220, 0.5); font-size: 1em;">
  <b>
    <a style="color: #a00000;" href="/littlenavmap-faq.html#windows-download">► Read here if you have problems downloading Little Navmap for Windows</a><br/>
    <a style="color: #a00000;" href="https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/INSTALLATION.html#macos">► See here if you have problems running Little Navmap on macOS</a><br/>
  </b>
</p>

## The Little Navmap Handbook

| ---- | ---- |
| [![The Little Navmap Handbook](assets/images/32/Cover-page-LNM-3.2.2-Portrait_small.jpg)](https://flying-low.net/product/littlenavmap/) | [**► Flying Low: The Little Navmap Handbook - Updated for Little Navmap 3.2 Versions**](https://flying-low.net/product/littlenavmap/) **The Comprehensive Illustrated Guide to Little Navmap by Dave Britzius: 570+ Pages** |

## Little Navmap Links

[**► User Manuals**](/manuals.html)

[**► Screenshots**](littlenavmapscreens.html)

-----

[**► Contact and Support**](contact.html) Links, support forum and email.

[**► Support Forum at _Avsim_**](https://www.avsim.com/forum/780-little-navmap-little-navconnect-little-logbook-support-forum) Support and help for users. An ad-blocker like [uBlock Origin (uBO)](https://github.com/gorhill/uBlock) or [AdGuard](https://adguard.com) is recommended.

[**► Frequently asked Questions**](littlenavmap-faq.html) Solutions for known problems and more.


[**► Install Navigraph Navigation Data Updates**](littlenavmap_navigraph.html) Shows how to update the included Navigraph database to the latest cycle.

[**► Downloads**](https://www.littlenavmap.org/downloads) Aircraft performance profiles and more.

[**► Useful Software**](links.html) A link collection of helpful tools as well as open source tools used to create *Little Navmap*.

[► GitHub Profile](https://github.com/albar965) All my projects, releases, source code, issue lists and more.

## Little Navmap Donations

|  [![Donate](assets/images/donate.png)](donate.html) | **Donate to show your appreciation if you like my programs.**<br/><br/>**Spenden Sie, um Ihre Wertschätzung zu zeigen, wenn Ihnen  meine Programme gefallen.** |

## Little Navmap {#littlenavmap}

![Little Navmap](assets/images/navroute.png) **_Little Navmap_ is a power tool**, a free open source flight planner, navigation tool, moving map,
airport search and airport information system for **Microsoft Flight Simulator 2020, Microsoft Flight Simulator 2024, X-Plane 11, X-Plane 12, Flight Simulator X and Prepar3D** and is available for **Windows, Apple macOS and Linux**.

**_Little Navmap_ does not need a subscription, does not track its users and does not display advertisements.**

_Little Navmap_ comes with a **detailed user manual including several tutorials** which is available online as well as in PDF and other formats like EPUB.
**Help buttons** in all relevant areas of the program display corresponding chapters in the online manual on click.

A cycle 1801 database courtesy of Navigraph is included in the download and includes navaids,
airways, airspaces, procedures and more. The **navigation data can be updated using the [Navigraph
FMS Data Manager](https://navigraph.com/apps/navigation-data/fms-data-manager)** (subscription required).

**The navigaton data of _Little Navmap_ can be updated with Navigraph and it is also compatible with XPNavData.**

| ---- | ---- |
| [![Little Navmap 3.2 - Dark Mode, OpenTopoMap, Flight Plan Table, Airport Weather Report, Airport Tooltip on the Map and Procedure Search](assets/images/32/dark_small.jpg)](assets/images/32/dark.jpg) | [![Little Navmap 3.2 - Approach with TRICOLOR VASI, Airport Runway Information and Airport Tooltip in Procedure Search](assets/images/32/sandane_small.jpg)](assets/images/32/sandane.jpg) |

A widely configurable **map display** using the OpenStreetMap as a background map which is only one
option of many online and included offline maps. The map shows airports, navaids (VOR, NDB, ILS and
more), MORA (minimum off-route altitude) altitude grid, MSA (minimum sector altitude) diagrams,
airways, en-route holdings, airspaces, oceanic tracks, high altitude winds, AI or multiplayer
aircraft and ships as well as airport weather and winds aloft. A seamlessly integrated **airport
diagram** displays taxiways, displaced thresholds, overrun areas, aprons, parking spots and more.

| ---- | ---- |
| [![Little Navmap 3.2 - Spherical Projection, Thunderforest Map, Fuel Report and Airport Search](assets/images/32/spherical_small.jpg)](assets/images/32/spherical.jpg) | [![Spherical and OpenTopoMap](/assets/images/32/globe_small.jpg)](/assets/images/32/globe.jpg) |

Users can place **range rings**, **airport traffic patterns**, **holdings** or **minimum sector altitude diagrams** for visual guidance on the map.

Unlike static charts, *Little Navmap* allows you to customize the way the map is displayed.

| ---- | ---- |
| [![Little Navmap 2.4.4 winds aloft](assets/images/user_features_small.jpg)](assets/images/user_features.jpg) | [![Little Navmap 2.4.4 User Features](assets/images/wind_small.jpg)](assets/images/wind.jpg) |

It supports **approach and departure procedures like SIDs, STARs and final approaches**, offers a
widely configurable **automatic flight plan calculation** and **several export formats** like GFP (Reality XP GTN
and Flight1 GTN), FPL (Reality XP GNS), GPX, RTE, FLP and X-Plane FMS as well as drag and drop
flight plan editing on the map. The program can read the PLN, FMS and FLP and more flight plan formats.

Selecting departure and destination runways allows to have extended runway center lines and vertical guidance in the elevation profile.

Flight plans formats can be exported using the **flight plan multiexport** feature with one click.

Flight plans can be easily exchanged with **SimBrief**.

**Keyboard shortcuts** help to access most functions without mouse.

An **elevation profile** is shown for the flight plan allowing to find a safe cruise altitude also
displaying top of climb, top of descent and procedure altitude restrictions. Calculated and shown
climb as well as descent paths adhere to altitude restrictions.

**Aircraft performance and fuel planning** is included which automatically considers winds aloft for
fuel, top of climb and top of descent calculation. Performance values can be collected
automatically during flight and can be merged into the currently profile at any time.

**Search** functionality allows to look for airports, navaids, procedures, user defined waypoints and
logbook entries by a large amount of criteria also including a spatial search.

Userpoint functionality allow to place, edit and export **user defined features like points of
interest**, visual reporting points and more on the map. Import and export of CSV, X-Plane and Garmin
files.

_Little Navmap_ comes with its own **logbook** allowing to automatically record, search and edit
logbook entries. The logbook records the flight plan and the flown track which can be exported to
GPX files.

**Oceanic NAT tracks** can be downloaded, shown on the map and can be used for
automatic flight plan calculation.

| ---- | ---- |
| [![Little Navmap 2.4.4 Logbook](assets/images/logbook_small.jpg)](assets/images/logbook.jpg) | [![Little Navmap 2.2.2 Airport Weather](assets/images/airportweather_small.jpg)](assets/images/airportweather.jpg) |

The program can generate an **ATS route description** from flight plans and vice versa where the output
is widely configurable.

Display of clients and centers of **VATSIM, IVAO, PilotEdge** and custom online networks.

_Little Navmap_ features its own internal **web server** which allows to follow aircraft progress from
any device across a network.

**Supported Flight Simulators:** All FSX versions from SP2 up, Flight Simulator - Steam Edition,
Prepar3D v4, v5, v6, Microsoft Flight Simulator 2020, Microsoft Flight Simulator 2024, X-Plane 11 and X-Plane 12.

**Supported platforms:** Windows 10/11, Apple macOS (Big Sur 11 or later) and Linux (64 bit only).
Note that Windows 7 is not supported.

[![Little Navmap](assets/images/Tipp_FSMagazin_D_Neu_2014_50.png)](https://www.facebook.com/FSMAGAZIN/posts/1349379408450042)

## Little Navconnect {#littlenavconnect}

![Little Navconnect](assets/images/navconnect.png) **_Little Navconnect_** is a
small free open source application that acts as an agent connecting *Little Navmap* with a flight
simulator remotely across the network.

**_Little navconnnect_ is included in the download archive of *Little Navmap*.**

**Supported Flight Simulators:** All FSX versions from SP2 up, Flight Simulator - Steam Edition,
Prepar3D v4, v5, v6, Microsoft Flight Simulator 2020, Microsoft Flight Simulator 2024, X-Plane 11 and X-Plane 12.

**Supported platforms:** Windows 10/11, Apple macOS (Big Sur 11 or later) and Linux (64 bit only).
Note that Windows 7 is not supported.

[**► User manuals for _Little Navmap_ and _Little Navconnect_**](/manuals.html)

[► GitHub _Little Navconnect_ Project and Sources](https://github.com/albar965/littlenavconnect)

----

![Little Navconnect](assets/images/littlenavconnect.jpg)

## Little Xpconnect {#littlexpconnect}

![Little Xpconnect](assets/images/xpnavconnect.png) **_Little Xpconnect_** is a X-Plane plugin that
allows *Little Navmap* and *Little Navconnect* to connect to X-Plane.

It is light weight, free and open source.

**_Little Xpconnect_ is included in the download archive and installation of *Little Navmap*. Do not try to download it elsewhere.**

The plugin can be easily installed from within *Little Navmap* in menu `Tools` -> `Install Little Xpconnect in X-Plane Plugins`.

**Supported Flight Simulators:** X-Plane 11 and X-Plane 12.

**Supported platforms:** Windows 10/11, Apple macOS (Big Sur 11 or later) and Linux (64 bit only).
Note that Windows 7 is not supported.

[**► _Little Navmap_ User Manual - Little Xpconnect**](https://www.littlenavmap.org/manuals/littlenavmap/release/latest/en/XPCONNECT.html)

[► GitHub _Little Xpconnect_ Project and Sources](https://github.com/albar965/littlexpconnect)

