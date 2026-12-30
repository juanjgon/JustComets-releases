<p align="center">
  <img src="images/justcomets.svg" width="112" alt="The JustComets icon: a comet on a night sky">
</p>

<h1 align="center">JustComets</h1>

<p align="center">
  <i>Astronomical tools, not just for comets</i>
</p>

<p align="center">
  <b>Plan the night, run it, measure and report your comets and asteroids, and make pictures to keep and to share - in one free program.</b>
</p>

<p align="center">
  Windows &middot; macOS &middot; Linux &middot; Raspberry Pi &nbsp;&nbsp;|&nbsp;&nbsp; English &middot; Espa&ntilde;ol &nbsp;&nbsp;|&nbsp;&nbsp; Freeware
</p>

<div align="center">

<!-- latest-version -->
### Download JustComets 2026.12.3 (beta)

**[Download for Windows](https://github.com/juanjgon/JustComets-releases/releases/download/v2026.12.3/JustComets-2026.12.3-setup-x64.exe)** - Windows 10 and 11, 64-bit, 134 MB<br>
**[Download for Linux](https://github.com/juanjgon/JustComets-releases/releases/download/v2026.12.3/JustComets-2026.12.3-x86_64.AppImage)** - 64-bit PC, AppImage, 146 MB<br>
**[Download for Raspberry Pi](https://github.com/juanjgon/JustComets-releases/releases/download/v2026.12.3/JustComets-2026.12.3-arm64.deb)** - Raspberry Pi 5, Raspberry Pi OS 64-bit (Debian 13), 109 MB<br>
**[Download for macOS](https://github.com/juanjgon/JustComets-releases/releases/download/v2026.12.3/JustComets-2026.12.3-arm64.dmg)** - macOS 14 or later, Apple silicon, 139 MB

Released on 2026-12-30 &nbsp;&middot;&nbsp; [How to install](#download-and-install) &nbsp;&middot;&nbsp; [What is new](RELEASE-NOTES.md) &nbsp;&middot;&nbsp; [All versions and checksums](../../releases)
<!-- /latest-version -->

</div>

<p align="center">
  <img src="images/annotation-real.jpg" width="860" alt="Comet 10P/Tempel 2, green among the stars, with the band that Image Annotation writes under the picture">
  <br>
  <sub>Comet 10P/Tempel 2, from the author's observatory. The band under the picture is written by JustComets.</sub>
</p>

---

JustComets is a desktop program for observers of comets and asteroids. It follows a night from start to end: which
targets are worth observing and when, the telescope that observes them, where each target was and how bright, the report
for the Minor Planet Center, how fast an asteroid turns, the finished picture. Each part is a module of its own: use
only the ones you need, beside the programs you already have.

| Before the night | At the telescope | After the night |
| --- | --- | --- |
| [Observation Planner](#observation-planner) | [Observatory Control Center](#observatory-control-center-beta) (beta, Linux and Raspberry Pi), or the capture program you use now | [Astrometry and Photometry](#astrometry-and-photometry)<br>[Image Processing](#image-processing)<br>[Image Annotation](#image-annotation) |

- **[The modules](#the-modules)** - what each one does, with a picture
- **[A tour of the features](FEATURES.md)** - everything JustComets does and how you work with it, without installing it
- **[Which module runs where](#which-module-runs-where)** - the four systems
- **[Release notes](RELEASE-NOTES.md)** - what is new in each version
- **[Download and install](#download-and-install)** - Windows, macOS, Linux and Raspberry Pi

> **Languages:** JustComets - the whole program and its help, with the user's manual, the tutorials and the
> reference - is in **English** and **Spanish** (*espa&ntilde;ol*). It follows the language of your system at first,
> and **Settings** changes it. These pages are in English.

> [!WARNING]
> **JustComets is in an early beta.** It is complete enough to be used and tried, but it has not yet been proven over
> many nights by many observers, and it can still make mistakes. Please check its results:
>
> - **Night plans.** A plan exported for N.I.N.A., KStars/Ekos, CCDCommander or the ASIAIR moves your mount by itself.
>   Look at every plan in the program that runs it, and run it at first with you beside the telescope, ready to stop
>   it, before you leave a night unattended. The planner plans within the limits you give it; it does not protect your
>   mount, so check its limits yourself.
> - **The Observatory Control Center** moves your mount itself. A fault of the program, of a driver or of a setting can
>   drive the telescope into its pier and damage it. [Read this first](#observatory-control-center-beta).
> - **Astrometry and photometry.** Check every position and magnitude before you send a report to the Minor Planet
>   Center - the fit of each measurement, its O-C against the prediction, the frames themselves - and send to the
>   MPC's test service first. A report sent to the MPC's production service is published.
>
> You use JustComets at your own risk (see the license, in [English](LICENSE.txt) or in [Spanish](LICENSE-es.txt)).

## Which module runs where

| Module | Windows | macOS | Linux, 64-bit PC | Raspberry Pi 5 |
| --- | :---: | :---: | :---: | :---: |
| Observation Planner | yes | yes | yes | yes |
| Astrometry and Photometry | yes | yes | yes | yes |
| Image Annotation | yes | yes | yes | yes |
| Image Processing | yes | yes | yes | yes |
| **Observatory Control Center** | - | - | **beta** | **beta** |

The Observatory Control Center runs on the computer the equipment is plugged into, through INDI. On Windows and macOS
the program does not have this tab, but its help describes it. RC Astro's tools, which three nodes of Image Processing can
run, do not exist for the Raspberry Pi.

## The modules

### Observation Planner

Which comets and asteroids can you observe tonight, when, and for how long? Give the planner your site, the night and
a list of targets: it fetches their positions from the Minor Planet Center or JPL Horizons, works out when each one is
high enough, the sky dark enough and the mount on the right side of the meridian, and fits one observing block per
target into the night.

![The Observation Planner: six targets planned through a night, with their table and the graph of their elevations](images/planner-window.png)

- **Find targets**: comets, near-Earth objects and asteroids from lists - the comets of the week, the comets observed
  lately (COBS), the newest comets, the MPC's files of all orbits -, each with what it does over your site tonight:
  how long it is up in the dark, its best altitude and when, its distance from the Moon. Or type them by designation
  or name.
- Near-Earth objects: the MPC's confirmation pages (NEOCP and PCCP), close approaches, the impact risk list and the
  NEOs needing observations, with a verdict for your telescope, where an uncertain object may be beside your camera's
  field, and a plan kept up to date while the pages change during the night.
- Your horizon in four directions or drawn point by point (the same file as N.I.N.A.'s), twilight, the Moon, block
  lengths, the meridian rules of your mount.
- A graph of the night with every target's elevation, blocks you can move, swap and fill by hand, and a sky chart.
- **Framing**: the field of your camera over the sky, with the coma and tails a comet may have; its center goes into the plan.
- **A page about any comet or asteroid**: its data from NASA/JPL, the introduction of its Wikipedia article, and its orbit in
  a graph that turns and moves in time.
- **The Moon and the planets**: the dark hours of every night of a year, the planets through the night, the events of
  Jupiter's moons, and planets as targets of the plan.
- Conjunctions of comets with deep-sky objects, planets and each other in the coming months, and an observing report
  as a PDF for visual observers.
- **Asteroids for a light curve**: those up for hours tonight whose rotation is unknown or unsure, with the exposure that
  suits each one.
- Exports for **N.I.N.A.**, **KStars/Ekos (StellarMate)**, **CCDCommander** and the **ZWO ASIAIR**, ready to run, and
  the night plan that the Observatory Control Center runs.

[More about the planner](FEATURES.md#observation-planner)

### Observatory Control Center (beta)

*On Linux and on the Raspberry Pi 5.* The rig in one tab: cameras, mount, focuser, filter wheel, camera rotator and sky quality meter, through
[INDI](https://indilib.org), the open system of drivers for astronomy equipment. Take the plan of the Observation
Planner, and it runs the night.

![The Observatory Control Center in the middle of a night on simulators: the last frame, the blocks of the plan and the red emergency stop](images/occ-night.jpg)

- **By hand**: single frames, GOTO, centering by plate solving, guiding, focusing with a live graph, and live stacking
  on the stars or on a moving comet.
- **By itself**: every block of a plan - slew, center, guide, take the frames - then the mount is parked, and a report
  and graphs say how the night went.
- **When something fails**: it waits for clouds to pass, recovers a device that stops answering, and when it no longer
  knows where the mount points it stops it and waits for you.
- **On your phone**: a page that shows the night while it runs, over your own private network. It only shows: nothing can be
  changed or stopped from it.
- **Limits you set** for the mount - the lowest elevation, the time past the meridian, how far the axis can turn -
  and an **EMERGENCY STOP** that is always in view.

> [!CAUTION]
> **This module is a beta version, and it moves real equipment.** It can malfunction, and it can physically damage your
> mount, telescope or cameras. The program asks you to accept this at the first click on the tab in each session.
>
> - **Stay beside the rig.** Try GOTO, **Stop**, the limits, plate solving and guiding yourself, ready to press
>   **EMERGENCY STOP** and to switch the mount's power off, before anything runs by itself. **EMERGENCY STOP** leaves a
>   mount that only tracks tracking: a second press within 5 s, **Stop mount** or the power switch ends that too. Keep people and cables
>   clear of a telescope that may move.
> - **It has been tried on one real rig only**: a Raspberry Pi 5, a Star Adventurer GTi mount and two ZWO cameras, the
>   author's. What has worked there: taking frames, GOTO, the tracking limits, parking, plate solving and centering, guiding, and nights
>   from a plan.
> - **What went wrong there**: during a night, JustComets once started the mount's driver again by itself, and its next
>   GOTO drove the telescope below the horizon. That was corrected, but the correction has been checked only indoors.
> - **Tried only on simulators so far**: the automatic meridian flip, the sky scan, focuser and autofocus, polar
>   alignment without seeing the pole, live stacking, a filter wheel, a camera rotator, a sky quality meter, recovering from faults and clouds (it failed the one time
>   it was tried on the real rig, and was corrected since), and any equipment plugged into a Linux PC.
> - **It is not a safety device**: its limits, **EMERGENCY STOP** and its warnings can fail too. Have a way to cut the
>   mount's power that does not go through the computer.
> - **An INDI server has no password**: use it only on a network you trust.
>
> You use it with your equipment at your own risk, and supervising it, its limits and its safety are your responsibility
> (sections 7 and 8 of the license, in [English](LICENSE.txt) and in [Spanish](LICENSE-es.txt)). If you leave a night
> alone, you take on that risk too.

To try it without equipment, install INDI and use the built-in profile **Simulators**.

[More about the Observatory Control Center](FEATURES.md#observatory-control-center)

### Astrometry and Photometry

From the frames of a night to a report for the Minor Planet Center. JustComets calibrates the frames, plate-solves
each one against the Gaia catalog, finds the known comets and asteroids in them, and lets you measure the target with
a double click - in single frames or in stacks that follow its motion.

![Astrometry and Photometry: a comet measured in a plate-solved frame, with the fit of its centroid and the result](images/astrometry-measure.jpg)

- FITS frames, also compressed with fpack (`.fz`) as public archives give them; plate solving with its own solver
  against Gaia (online, or offline from catalog files), or with ASTAP.
- Positions and magnitudes measured together, with the quality of the report graded before you send it.
- Comet photometry in the way of FoCAs (Cometas_Obs), the coma and the tail measured, ADES and 80-column reports, and
  sending to the MPC after your confirmation.
- Candidates of the confirmation pages: found in your frames with the area where each may be, stacked on their
  motion, checked, measured also when they trail, reported the way the MPC asks for, with its answer beside each
  observation.
- **The rotation of an asteroid**: its light curve over one night or several, with comparison stars the program
  chooses, gives the rotation period and the amplitude, with the evidence and a suggested quality code, and the
  files to report it: the pictures and the line for the Minor Planet Bulletin, and an ALCDEF file.
- Your positions compared with those of other stations, and annotated images and animated GIFs of the night in two
  layouts.

[More about astrometry and photometry](FEATURES.md#astrometry-and-photometry)

### Image Annotation

A comet picture ready to share: bands under the image, above it or laid over it, with the object's full name, your
equipment, the exact observation from your MPC report and the observing geometry - and marks that point at the object,
enlarged details of its coma, the dust tail the comet should have and the names of the sky around it.

![Image Annotation: a comet marked by two lines, with the band of the observation under the picture](images/annotation-graphics.png)

- The observation taken from your MPC report (from Astrometry and Photometry or any other program), the full name
  and the distances, elongation, phase and magnitude of the night fetched online - or typed by hand.
- Each set of texts - object, exposures, equipment, credit, astrometry, geometry, notes - in the corner you choose;
  your telescope, camera and site kept as presets for each setup.
- Marks on the object, and enlarged details in a corner, also in false color or with isophotes to show a coma's shape.
- From the picture's plate solution: the dust tail model of a comet (syndynes and synchrones), and a sky overlay that
  names the stars, deep-sky objects, constellations, planets and the other comets and asteroids of the field.
- A JPG, PNG or TIFF, with a name suggested from the observation (`c2099a1-20261012-950.jpg`); the picture you opened
  changes only when you choose to overwrite it.

[More about image annotation](FEATURES.md#image-annotation)

### Image Processing

From the frames of a night to a finished picture, in a network of nodes that you link and can change at any time:
the network keeps the recipe, not only the result, and no file you read is ever changed.

![Image Processing: the actions, the nodes, the viewer with a picture, its parameters and the network that made it](images/imaging-tab.jpg)

- FITS (also compressed with fpack, `.fz`), TIFF, PNG and JPG frames; calibration, debayer, frame measurement and
  selection, alignment on the stars or on the comet, integration with rejection, drizzle and mosaics.
- **Comet integration**: the comet without the stars, the stars without the comet, and both together - also when the
  comet moves too little for the star trails to be rejected; then **Comet portrait** joins them into one picture, and
  **Comet gas and dust** shows the comet's gas and dust apart.
- Background, color calibration (also photometric, with Gaia), stretch, curves, noise reduction, deconvolution, local
  contrast, masks, LRGB and narrowband palettes, pixel math.
- **Subnetworks and custom nodes**: several nodes as one, with the settings you choose on the outside, kept for every
  project or shared as a file. Three are ready to use: Calibration, Deep-sky stack and Comet stack.
- Ready-made networks for one-shot color, comets, mono LRGB and narrowband; fast on long sequences of large frames.

[More about image processing](FEATURES.md#image-processing)

### In every module

- **Help in the program** (the tab **Documentation**): a user's manual, a reference of every control and every node, tutorials and a glossary,
  in English and Spanish. **F1** opens the entry of whatever is under the mouse.
- **Your data stays yours**: no account, no tracking; the internet is used only to ask public services for the data
  a feature needs, and much of the work goes on offline.
- A backup of every setting and preset in one file, to bring back after a broken disk or on another computer.
- A dark and a light look, or the one of your system.

## Download and install

<!-- latest-files -->
The files of the latest version, **2026.12.3 (beta)** - a click on a file downloads it. Every version, with its
checksums, is on the [releases page](../../releases).

| System | File | Size |
| --- | --- | --- |
| Windows 10 and 11, 64-bit | [`JustComets-2026.12.3-setup-x64.exe`](https://github.com/juanjgon/JustComets-releases/releases/download/v2026.12.3/JustComets-2026.12.3-setup-x64.exe) | 134 MB |
| Linux, 64-bit PC (glibc 2.28 or newer, such as RHEL / Rocky 8, Debian 10, Ubuntu 20.04 and later) | [`JustComets-2026.12.3-x86_64.AppImage`](https://github.com/juanjgon/JustComets-releases/releases/download/v2026.12.3/JustComets-2026.12.3-x86_64.AppImage) | 146 MB |
| Raspberry Pi 5, Raspberry Pi OS 64-bit (Debian 13 "trixie" or later) | [`JustComets-2026.12.3-arm64.deb`](https://github.com/juanjgon/JustComets-releases/releases/download/v2026.12.3/JustComets-2026.12.3-arm64.deb) | 109 MB |
| macOS 14 Sonoma or later, Apple silicon | [`JustComets-2026.12.3-arm64.dmg`](https://github.com/juanjgon/JustComets-releases/releases/download/v2026.12.3/JustComets-2026.12.3-arm64.dmg) | 139 MB |
<!-- /latest-files -->

`SHA256SUMS.txt` on the releases page has the SHA-256 checksum of every file. Please compare it with your download:
`Get-FileHash <file>` in Windows PowerShell, `sha256sum <file>` on Linux and the Raspberry Pi, `shasum -a 256 <file>` on macOS.

**Windows.** Run the setup. It can install for all users or for you only. Uninstalling never
removes your observations, and keeps your settings unless you ask for them to be removed.

Windows may show "Windows protected your PC". It means that Windows does not know the file, not that it found something
bad in it: the setup has no digital signature, and Windows warns about such programs until many people have installed
them, again with every new version. Download it only from this page, compare its SHA-256 as above, and if it is the same
choose **More info**, then **Run anyway**. If there is no **Run anyway**, the PC accepts only programs that Windows knows
or that are signed (the Smart App Control of Windows 11, or the rules of a company or a school), and JustComets cannot be
installed while that is so.

**Linux, 64-bit PC.** The AppImage is the whole program in one file: nothing is installed in the system.

1. Put the file where you keep programs, for example a folder `Applications` in your home folder.
2. Allow it to run: in the file manager, **Properties > Allow executing file as program**, or in a terminal
   `chmod +x JustComets-<version>-x86_64.AppImage`.
3. Start it with a double click, or with `./JustComets-<version>-x86_64.AppImage`. At its first start it asks
   whether to add itself, with its icon, to the applications menu; its **Settings** window adds or removes the entry
   later.

If it does not start and says that FUSE is missing (some recent systems no longer install it by themselves), install
your system's FUSE package, or start it with `--appimage-extract-and-run`. To update, put the new AppImage in place of
the old one and start it once: the menu entry follows it. To remove JustComets, remove the menu entry in **Settings**
and delete the file; your settings (`~/.config/JustComets`) and data (`~/.local/share/JustComets`) stay until you
delete them.

**macOS.** Open the disk image and drag **JustComets** to **Applications**. The app is not notarized by Apple, so
macOS refuses to open it the first time: open **System Settings > Privacy & Security** and choose **Open Anyway**
(once).

**Raspberry Pi.** For a Raspberry Pi 5 with the 64-bit Raspberry Pi OS based on Debian 13 "trixie" or later, with its
desktop. In a terminal, in the folder of the download:

```
sudo apt install ./JustComets-<version>-arm64.deb
```

apt also installs what the program needs from the system, Qt 6 among it, so the Pi has to be online. To update, install
the newer package the same way. A Pi that stays at the telescope can start JustComets when its desktop starts:
`justcomets-autostart enable`.

**For the Observatory Control Center**, on Linux or on the Pi, install two more things yourself; they are not part of
JustComets:

- **INDI**: its server and the drivers of your equipment. It needs INDI 2.2, from the INDI project's own
  packages: those of Debian and Raspberry Pi OS are older.
- **ASTAP** with a star database, to center targets at a telescope without internet.

The program's help says how, under **Documentation > Getting started > Installing**.

> JustComets is in an **early beta** (see the warning at the top of this page): check its plans and its measurements
> before you rely on them. Your reports of what does not work help it most ([below](#questions-and-bug-reports)).

## Other programs it can use

None of these is needed to start; none is part of JustComets.

- [INDI](https://indilib.org) (free, open source): the server and the device drivers that the Observatory Control Center
  works through. Only that module needs it.
- [ASTAP](https://www.hnsky.org/astap.htm) (free): an optional plate solver beside JustComets' own, which works
  without internet once its star database is installed.
- RC Astro's BlurXTerminator, NoiseXTerminator and StarXTerminator: three nodes of Image Processing run your own
  installed and licensed copy of RC Astro's stand-alone tools ([rc-astro.com](https://www.rc-astro.com/)).

## Online services and privacy

JustComets sends nothing to its author: no statistics, no tracking, no automatic update check. The button **Updates**
asks GitHub whether there is a newer version, only when you press it, and sends nothing about you or your computer (GitHub sees
your network address, as every web page does).
Some features ask public services for data - the Minor Planet Center, NASA/JPL (Horizons, the Small-Body
Database, Scout, the close approaches and Sentry's risk list), Gaia stars from CDS VizieR, ARI Heidelberg, the ESA Gaia Archive or GAVO, the weekly comet information of Seiichi Yoshida
(aerith.net), the COBS Comet Observation Database (cobs.si), the introduction of an object's article in Wikipedia, the summary of the
Asteroid Lightcurve Database (minplanobs.org) and images of the Digitized Sky Survey from CDS hips2fits or
NASA SkyView - and send them only what the question needs, such as a designation, an observatory code (or, without
one, the coordinates of your site), a time or a
field of the sky. Most are asked when you use them, a few by themselves: the MPC's orbit files are kept current every
week, and after a report was sent to the MPC the program asks it once what became of it; the manual lists the others. The
Observatory Control Center asks for the position of a comet or an asteroid before it points at one, and commands your
equipment over your own network only. Images and file names are never sent; your telescope and detector are named only in a report to the Minor Planet Center that you confirm. A report goes to the Minor Planet Center only
when you send it and confirm. The user's manual lists every service and what it receives.

## License

JustComets is **freeware**: free of charge for any lawful use - personal, educational, scientific, club or
professional - on any number of computers. It is **not open source**; its source code is not published.

You may pass the program on, free of charge and unchanged, with its license files. The complete terms are in
[LICENSE.txt](LICENSE.txt) (the JustComets Freeware License, shown by the installer and in the program's **About and
Licensing** page) and in Spanish in [LICENSE-es.txt](LICENSE-es.txt), which prevails; this summary does not replace them.

JustComets uses third-party components under their own licenses, listed in
[THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt): among them the Qt libraries under the GNU LGPL version 3 (where to
get their source is stated on every release page; the Raspberry Pi package carries no Qt and uses the system's), and
star, deep-sky and constellation tables adapted from HYG, OpenNGC (both CC BY-SA 4.0) and d3-celestial (BSD 3-Clause), and terms of the motion of
Jupiter's moons from Astronomy Engine (MIT).

## Questions and bug reports

Please open an [issue](../../issues), or write to [info@cieloprofundo.net](mailto:info@cieloprofundo.net) - also with
questions, ideas and requests for new features. It helps to give:

- the version (in the title of the main window and on the **About and Licensing** page) and your system;
- what you did, what you expected and what happened instead;
- for the Observatory Control Center: your mount, cameras and INDI version, and whether anything moved that should not.
  The night folder has the session log.

Please do not post anything you would rather keep private, such as your exact location or the headers of your image
files, or the logs of a night, which hold your name and site. E-mails to info@cieloprofundo.net are read by the author, Juanjo Gonzalez, and used only to answer them; they
are not passed on to anyone.
