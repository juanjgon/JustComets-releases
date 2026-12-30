# A tour of JustComets

*Astronomical tools, not just for comets*

What JustComets does and how you work with it, module by module - enough to know whether it is the program for you
without installing it. The pictures were made by the program itself, nearly all from made-up objects and made-up
nights. Inside
the program, the **Documentation** tab has the whole user's manual, a reference of every control and node, tutorials
and a glossary.

[Back to the front page](README.md) &nbsp;&middot;&nbsp; [Release notes](RELEASE-NOTES.md) &nbsp;&middot;&nbsp;
[Download](../../releases)

**Contents**

- [A night with JustComets](#a-night-with-justcomets)
- [A near-Earth candidate, from the page to the MPC](#a-near-earth-candidate-from-the-page-to-the-mpc)
- [Observation Planner](#observation-planner)
- [Observatory Control Center](#observatory-control-center) (beta)
- [Astrometry and Photometry](#astrometry-and-photometry)
- [Image Annotation](#image-annotation)
- [Image Processing](#image-processing)
- [The whole program](#the-whole-program)
- [What JustComets needs](#what-justcomets-needs)

For observers of near-Earth objects: [finding and planning them](#near-earth-objects-and-candidates),
[measuring them](#candidates-of-the-confirmation-pages) and
[reporting them](#reports-of-candidates-and-of-your-own-discoveries). For observers of asteroids:
[the rotation period from the light curve](#the-rotation-of-an-asteroid).

## A night with JustComets

JustComets has one module for each part of a night of comet and asteroid observing. Each is a tab of the main window,
and each works on its own: use the ones you need beside the programs you already have. Four of them are in the program for
every system; the Observatory Control Center is in those for Linux and the Raspberry Pi 5
([what runs where](#what-runs-where)).

| Before the night | At the telescope | After the night |
| --- | --- | --- |
| **Observation Planner**: which targets, when and for how long; the plan handed to the program that runs it. | **Observatory Control Center** (beta, on Linux and the Raspberry Pi) or your capture program (N.I.N.A., KStars/Ekos, CCDCommander, the ASIAIR) runs the plan. | **Astrometry and Photometry**: positions and magnitudes, the report to the MPC, an asteroid's light curve. **Image Processing**: the picture. **Image Annotation**: the picture with its observation, to share. |

The modules hand things on through files you keep: the plan file of the planner, the FITS frames of the night, the
reports and the pictures - the MPC report of Astrometry and Photometry, for example, gives Image Annotation its
observation.

## A near-Earth candidate, from the page to the MPC

A new object on the Minor Planet Center's NEO Confirmation Page needs follow-up within hours: it is faint, often fast,
and not quite where its prediction puts it. JustComets takes it through the whole night, in two modules.

1. **Is it for my telescope?** The planner's **Find targets** reads the confirmation pages and says, for each object,
   what your site sees of it tonight and whether your telescope can do it - feasible with the minutes it costs,
   marginal or not feasible, and why - and draws where it may be beside your camera's field
   ([more](#near-earth-objects-and-candidates)).
2. **Plan it.** Add it to the targets, or into a free gap of a plan under way: its exposure follows its motion, and a
   block warns when the object crosses too much of the field. Export the plan for your capture program.

![The target table: a block that warns that its object crosses half the field before the block ends](images/planner-warnings.png)

3. **Find it in the frames.** Astrometry and Photometry draws the candidate's uncertainty cloud over each frame - it
   may be at any of its points - and stacks the frames on its motion, so that a candidate no single frame shows comes
   out of the noise ([more](#candidates-of-the-confirmation-pages)).

![One frame of a faint candidate, with its predicted place and its uncertainty cloud](images/astrometry-candidate-frame.jpg)

4. **Be sure, and measure.** **Check detection** finds it, or not, in three separate stacks; a fast one that draws a
   line in one exposure is measured as a trail; the uncertainty of your clock is counted with that of the position.

![A fast candidate measured as a trail, with the fit across it](images/astrometry-trail.jpg)

5. **Report it.** Report quality looks at each night's positions and at your O-C along and across the motion, beside
   those of the other stations; the report goes to the MPC in the batches it asks for, and the table then says what
   became of each observation ([more](#reports-of-candidates-and-of-your-own-discoveries)).

![Report quality of two candidates: graded Good, with the O-C along and across the motion](images/astrometry-candidate-quality.jpg)

Four tutorials in the program follow a made-up candidate through these steps: find and plan it, observe it, measure it,
report it. A fifth is for an object of your own that is in no list.

## Observation Planner

The planner answers one question: which comets and asteroids can I observe tonight, when, and for how long?

![The Observation Planner: six targets planned through a night](images/planner-window.png)

### Planning a night

![The settings above the table: targets, session, constraints and options](images/planner-settings.png)

1. **Your site**: your MPC observatory code (its coordinates are downloaded once) - or, without a code, your own site
   by its longitude, latitude and altitude - and its time zone, with summer time.
2. **The night**: the evening it begins; it runs from sunset to sunrise, or between times you type. **Start Now**
   plans the rest of the night under way.
3. **The targets**: up to 80, typed by designation or name - comets (`10P`, `C/2026 A2`), numbered asteroids,
   provisional designations, names - or chosen from the lists of **Find targets** ([below](#finding-targets)).
4. **The positions**: from the Minor Planet Center or NASA/JPL Horizons. The Sun and the Moon are computed on your
   computer.
5. **The rules** of your sky and your mount, and **Fetch and plan**.

### The rules of a plan

Each target gets one uninterrupted block of whole minutes. The planner fits as many targets as it can first, and only
then gives extra time to the ones you prioritize.

| Rule | What it means |
| --- | --- |
| Horizon | The lowest elevation to the east, south, west and north, joined smoothly: trees, roofs, haze. |
| Darkness | Blocks only while the Sun is low enough (astronomical twilight at first). |
| Block length | The shortest block worth making and the longest one, in whole exposures. |
| Gaps | Time between two blocks for the mount to move and settle. |
| Meridian | Whether a block may cross the meridian: freely when your mount flips by itself, or within limits you set after the transit. |
| One side | Only east or only west of the meridian, below a highest elevation. |
| Preferences | Avoid the Moon; prefer brighter targets, or give fainter ones a longer slot by their magnitude. |

### Reading and changing the plan

![The target table: one row per target with its block, elevations, transit, position, motion, magnitude and distances](images/planner-table.png)

The table says, for each target, whether it was scheduled and if not why, its block, its elevation at both ends, its
transit, its position and motion, its predicted magnitude and its distances from the Earth and the Sun. Set the
exposure of each target in its row: the number of frames of its block follows from it. Two columns say what a
target passes close to tonight - Messier and Caldwell objects, planets and other comets within 3 degrees, NGC and IC
objects within half a degree - and which stars of magnitude 8 or brighter it passes within an arcminute of during
its block, with the time, so that a star on the nucleus can be avoided.

![The graph of the night: twilight, the Moon and every target's elevation, with the blocks of the plan drawn thick](images/planner-graph.png)

The graph shows the night with its twilight, the Moon and its phase, and every target's elevation, the blocks of the
plan drawn thick. Change the plan by hand in it:

- **drag a block** anywhere in its column - dropped on other blocks, the planner swaps or moves them aside so that
  everything still fits;
- **drag its start or end** to make it shorter or longer;
- **Fill gaps** stretches blocks into the free time beside them, **Switch Slots** swaps two targets' times, and
  **Undo** / **Redo** take changes back.

Every change by hand is checked against the same horizon, darkness and meridian rules as the plan.

**Show visible horizon** marks in the graph, in orange, when a planned target is hidden behind your trees or walls. Draw
that horizon in the window **Horizons** - a line of azimuth and altitude points on a panorama of your site - or open
the custom horizon file you already use in N.I.N.A.: it is the same file. The **Sky chart** tab shows the sky of the
night with that horizon over it, the planned targets where they are, and the path of the one you select.

**Sessions** keep a whole night - targets, exposures, rules, the fetched positions and your changes - and open again
without the internet. **Presets** keep the rules of a site or a setup under a name.

**Conjunctions** looks ahead: for every comet of the MPC's comet file, day by day over the coming months, it finds
when the comet passes close to a deep-sky object, a planet or another comet - brighter than a magnitude you set, far
enough from the Sun to be seen - in a second or so. Select one, and the sky behind it is shown: the object, the comet
at its closest, its path with the hours or the dates, north and east and a scale bar, over the bright stars or, when you
ask for it, over an image of the Digitized Sky Survey in color, as bright as you like. The list, with the pictures you
got or with all of them downloaded in one go, becomes a PDF to print or to share, and one picture a PNG of 3600 x 2700
pixels with the sky downloaded at that size; every image carries its credit, and none of them is for commercial use.

**Auto exposure** sets the exposure time of each target from its motion - the longest in which it moves no more than
a part of a star's size on your sensor, between a shortest and a longest exposure and in steps of your choice.

### Framing a comet

Where do you point the camera so that the tail fits? **Framing** draws the field of your telescope and camera over the bright
stars or an image of the Digitized Sky Survey, with the coma, the ion tail and the dust tail that an average comet would have
that night - worked out from its orbit and its magnitude, a guide and not a prediction, which you can correct for each
comet. Move and turn the field until the picture is as you want it. Its center then follows the comet through the night, or stays at one
place of the sky, and goes into the plan and every export. Your telescopes and cameras are kept by name, the picture can be saved, and
**Conjunctions** can show the same tails.

### A page about an object

**Object page...**, a right click away in the list of targets and in **Find targets**, tells what is known of a comet or an
asteroid: who discovered it and when, its orbit, its size and rotation, its next close approaches, all from NASA/JPL's
Small-Body Database, and the introduction of its Wikipedia article. Beside it is its orbit among those of the planets: turn it, zoom in, and
move or play the time. Both services are asked only when you open a page, and the pages you read stay on your computer.

### The Moon and the planets

The tab **Moon** answers the question before the plan: which night? It shows the Moon of each night of a month, with the hours of
dark sky it leaves at your site, and those hours for 12 months in one strip; choose a night to see it in detail, and **Plan this
night** takes the planner there.

The tab **Planets** shows how high each planet is through the night, with its brightness, its size and when it rises and sets, and
puts it into the plan as any other target. It lists the events of Jupiter's four large moons - transits, shadows, eclipses,
occultations - for the night or up to 30 days ahead, at first only those you can see from your site, good to about a minute (a few
minutes for Callisto), and draws Jupiter at any moment; the transits of the Great Red Spot, the rings and moons of Saturn, and the next
oppositions, elongations and conjunctions are there too. Both tabs work without the internet.

### Finding targets

The planner opens on the tab **Find targets**: choose comets, near-Earth objects or asteroids, choose a list, and see what
each object does over your site tonight - whether and for how long it is up in the dark, its best altitude and when, how
far from the Moon - before you put it into your plan.

![Find targets: a list of comets, with the altitude of the selected one through the night](images/planner-find-comets.png)

Comets come from Seiichi Yoshida's weekly page (aerith.net), from COBS, the Comet Observation Database, with the
brightness its observers saw lately, from the Minor Planet Center's newest comets and from its file of all comet orbits;
asteroids and near-Earth asteroids from its files too. Where each object is and how high it gets are worked out on your computer from the
MPC's orbits, without asking any service, and **Fetch details** asks for the exact ephemeris of the one you select. Filter by name, magnitude, altitude and
**Observable tonight**, then **Add to targets**. The lists read last stay on your computer for a night without the
internet.

### Asteroids for a light curve

A list of its own (**1**) finds the numbered asteroids that are up for hours tonight and whose rotation is still unknown or unsure.
Each has its known period and how sure it is, its amplitude, how many turns fit in the night, a warning when it is a binary
or tumbles, and the exposure that shows its curve well (**5**). **Add for the whole night** (**6**) gives it one long block. The light
curves other observers share as ALCDEF files can be looked at first.

![Asteroids for a light curve: what is known of each one's rotation, and the night of the selected one](images/planner-lightcurve-tab.png)

The known periods come from NASA/JPL's Small-Body Database and the Asteroid Lightcurve Database (Warner, Harris and Pravec
2009, Icarus 202, 134-146), read only when you press their buttons (**3**).

### Near-Earth objects and candidates

The same tab answers the question of an observer who follows up new discoveries: what is worth observing
from here tonight, and can my telescope do it?

![Find targets: the candidates of a confirmation page, the verdict for the telescope, and where the selected one may be](images/planner-find.png)

It reads these lists when you ask for them:

| List | From | What it has |
| --- | --- | --- |
| NEO Confirmation Page (NEOCP) | Minor Planet Center | New objects that may be near the Earth and wait for confirmation |
| Possible Comet Confirmation Page (PCCP) | Minor Planet Center | New objects that may be comets |
| Close approaches | NASA/JPL | Known objects that pass the Earth, within the days and the distance you choose |
| Impact risk list (Sentry) | NASA/JPL | Objects with a possible impact, with its probability and the Palermo and Torino scales |
| NEOs needing observations | Minor Planet Center | Objects with a poorly known orbit, by the date they were last observed |

- **A verdict for your telescope.** From its aperture, your camera and your sky - or the limiting magnitude you know
  it has - each object is feasible, with the minutes it costs, marginal or not feasible, with the reason.
- **What your site sees.** The motion, the altitude now and at its best, the hours it can be observed and its distance
  to the Moon, from the object's own ephemeris; the scores and the impact rating of NASA/JPL's Scout beside the MPC's.
- **Where it may be.** The uncertainty cloud of the selected object, or the error ellipse of one with a designation,
  beside the field of your camera, over the next 12 hours.
- **Into the plan.** Add the ones you choose: a candidate's block is as long as its verdict asks for, the exposure
  follows the motion, and a block warns when the object crosses too much of the field or when one field does not hold
  its uncertainty. **Add and plan in a free gap** takes in an object that turns up during the night without moving any
  other block.
- **During the night.** Leave the automatic refresh on: **Changes** says what is new, what got new
  observations and what became of the objects that left a page. A planned candidate that moved is marked, and **Update
  plan** takes its newer positions; then export the plan again.

![The panel My telescope: what the verdicts are worked out from](images/planner-find-telescope.png)

### The observing report

**Report** writes the planned night as a PDF for visual observers: a data list of one or a few pages, or a full
report with a page for each object - a wide and a narrow finder chart with stars to magnitude 12 from Gaia DR3, the
object's way through the night with a mark for each hour, comparison stars labeled with their V magnitudes, an
hourly ephemeris with the directions of the tails, and an observation form in the order of the ICQ and COBS reports;
bold, with the constellation figures and the object's constellation, made to be read under a red lamp.

### Exporting the plan

![The settings of the N.I.N.A. export](images/planner-export-nina.png)

| Export | For | What it writes |
| --- | --- | --- |
| N.I.N.A. advanced sequence | N.I.N.A. 3.2 or later | One target per block, waiting for its start, slewing, plate solving and centering, autofocus and guiding when chosen, light frames until the block ends, meridian flips; unpark and park, cooling and warming; when chosen, a filter of its own for a comet, N.I.N.A.'s autofocus triggers, connecting the equipment, and tonight's comets in N.I.N.A.'s Targets panel. |
| StellarMate / Ekos plan | KStars/Ekos | A schedule with a capture sequence per target, with your folders, filter, camera format, gain, offset and the handling of aborted jobs. |
| CCDCommander plan | CCDCommander | A list of actions: wait, slew, plate solve and sync, images, guiding and dithering, a hard stop at the end of each block. |
| JustComets night plan | JustComets' own Observatory Control Center | The blocks with the positions of each target through its block, as a `.jcplan` file. On the same computer no file is needed: **From planner** takes the plan. |
| ZWO ASIAIR targets | The ASIAIR app | The targets and their positions, to paste into its plan. |
| ASCII table | Reading, printing | The rules, the blocks and the targets left out. |

Positions are J2000 at the middle of each block; each export asks for the time zone of
the computer that will run it and shows the first block on its clock.

## Observatory Control Center

**A beta version, on Linux and on the Raspberry Pi 5.** One tab for the rig: cameras, mount, focuser, filter wheel, camera rotator and
sky quality meter. It
takes frames, points and centers the telescope, guides, focuses, stacks live, and runs a whole night from a plan.

> [!CAUTION]
> **It moves real equipment, and as a beta version it can malfunction and physically damage it.** The program asks you to
> accept this at the first click on the tab in each session. Stay beside the rig until GOTO, **Stop**, the limits, plate
> solving and guiding have all worked on it, and read [what has been tried](#what-has-been-tried) first.
> It is not a safety device: its limits, its emergency stop and its warnings can fail too. On the author's rig JustComets once
> restarted the mount's driver by itself, and its next GOTO drove the telescope below the horizon ([more](README.md#observatory-control-center-beta)).

![The tab: the equipment at the left, the last frame, the activity, and at the right the status, the modes and their options](images/occ-tab.jpg)

**1** the equipment &nbsp;&middot;&nbsp; **2** the images &nbsp;&middot;&nbsp; **3** the activity &nbsp;&middot;&nbsp; **4** the status and the emergency stop
&nbsp;&middot;&nbsp; **5** what you want to do now &nbsp;&middot;&nbsp; **6** its options

### What runs where

The program works through [INDI](https://indilib.org), the open system of drivers for astronomy equipment, on the computer
the equipment is plugged into. INDI is not part of JustComets: you install its server and the drivers of your devices, and
JustComets starts and stops them.

![JustComets, the INDI server, the drivers and the equipment](images/occ-parts.svg)

| | Raspberry Pi 5 | Linux, 64-bit PC | Windows, macOS |
| --- | --- | --- | --- |
| The tab | yes (beta) | yes (beta) | no; the help describes it |
| Start INDI, run a night from a plan | yes | yes | - |
| Start by itself with the desktop | `justcomets-autostart enable` | - | - |
| Take a night up again after the program ended | yes | yes | - |
| Take a night up again after the computer restarted | no: the mount's position is then not known | no | - |

A Pi needs no screen: a remote desktop (VNC) shows it on your desk. On Windows and macOS, plan the night, carry the plan file
to the rig, and work on the frames afterwards.

### Taking frames and pointing

- **Preview**: one frame at a time, with binning, filter, a part of the sensor and the cooler. Over the image: the size of
  the stars, the background, the target, north and east, the known objects of a solved frame.
- **GOTO**: a comet, an asteroid or a candidate of the confirmation pages looked up for your site and this moment, a
  Messier, Caldwell, NGC or IC object from a table in the program, or your own coordinates.
- **Centering**: after the slew a short frame is plate-solved and the mount corrected until the target is in the middle.
- **Saving**: FITS files with a complete header, in a folder for each night, ready for Astrometry and Photometry and for
  Image Processing. **Session images** lists the night's frames and marks the ones with larger stars, fewer stars or a
  brighter sky.

![A frame that was plate-solved: the target in the middle, north, east and the scale](images/occ-solved.jpg)

### Mount safety

- **Limits you set**: the lowest elevation, the time past the meridian, and how far the right ascension axis can turn. A mount
  that crosses one is stopped, and a GOTO that would cross one soon is refused. They are watched only while JustComets
  runs.
- **A position that cannot be trusted**: after a GOTO that went too low, motors that turn by themselves or a driver that
  started again elsewhere, the mount is stopped and moved no more until you have looked at it.
- **EMERGENCY STOP**: always in view; it acts at once, without a question. A mount that only tracks goes on tracking at
  the first press: a second press within 5 s, **Stop mount** beside it or the key Pause/Break stops that too.

These help you to supervise the mount; they do not replace you, nor the switch of its power supply.

![The mount's limits, at the bottom of the Telescope options](images/occ-telescope-limits.png)

### Guiding and focusing

**Guiding** follows one star of the guide camera, or several at once, calibrates itself, corrects the mount after every guide frame and dithers
between exposures. The graph shows the error, the pulses and the profile of the star.

**Focus** measures the stars of short frames while you move the focuser. **Autofocus** goes through a row of positions, fits a
curve and stops at its lowest point; a night can repeat it after a time, a change of temperature or when the stars grow.

![Focusing by hand at the left, the curve of an autofocus at the right](images/occ-focus-graph.png)

### A night from a plan

1. **Take the plan**: from the Observation Planner beside it, or from a night plan file (`.jcplan`) made on another
   computer.
2. **Preflight**: errors keep the night from starting - a device that is not connected, no calibration for the guider, a plan
   for another place -; warnings say what to know.
3. **Start night**: for each block the mount goes to the target, centers it, guides, and frames are taken until the block
   ends. You can pause, skip an object or end the night at any moment.
4. **The end**: the mount is parked, the camera warmed up and the report written; the computer can switch itself off.

![A night under way on simulators: the block that runs, the ones that follow, and the buttons of the plan](images/occ-night.jpg)

![The night drawn: when each block begins, and how many frames fit in it](images/occ-night-graph.png)

**When something goes wrong** the night waits for clouds to pass and tries again, goes on without a guide star if you want
it so, and connects or starts again a device that stops answering. If JustComets itself stops, INDI's watchdog driver
parks the mount after five minutes - but not after a loss of power, or when the INDI server or the mount's driver died.

**Night statistics** draws any earlier night: what the time went on, and the stars, their size, the background, the guiding
and the altitude of every frame.

![The statistics of a night: its time line, and every frame's stars and star size](images/occ-night-statistics.png)

**The night on your phone** is a page that JustComets serves from the rig computer: the block that runs and its frames, how
high the targets are, the guiding, the curves of the autofocus runs and what happened. It only shows; nothing can be changed or stopped from it. It reaches your
phone, wherever you are, through [Tailscale](https://tailscale.com), a private network between your own devices.

![The page on a phone: the night, its frames, the guiding, the focus and the events](images/occ-phone-page.jpg)

### Also

- **Live stacking**: a stack that grows while you watch, aligned on the stars or on a comet that moves, saved as FITS. Poor
  frames are left out, and the better ones count for more.
- **Sky chart**: the sky of the night over your site, with the targets of the plan and where the telescope points.
- **Sky scan**: the telescope looks at the sky cell by cell and draws a map of what trees and houses hide. The Observation
  Planner can use that map.
- **Polar alignment without seeing the pole**: a few plate-solved frames around the right ascension axis tell how far to turn
  the mount's two bolts.

![A sky map: open sky in green, what is hidden in red](images/occ-skymap.jpg)

![Polar alignment: raise the axis, and move it to the west](images/occ-polar-result.jpg)

### What has been tried

| On a real rig, the author's | Only on INDI's simulators so far |
| --- | --- |
| connecting, taking and saving frames, two cameras at once | the automatic meridian flip |
| GOTO, **Stop**, the tracking limits, parking | the sky scan |
| plate solving and centering | focusing with a motor focuser, and autofocus |
| guiding | polar alignment without seeing the pole |
| nights from a plan | live stacking, a filter wheel, a camera rotator and a sky quality meter |
| INDI's watchdog parking the mount | recovering from faults and clouds (tried once on the real rig, where it failed; corrected since), and taking a night up again |

The real rig is one: a Raspberry Pi 5, a Star Adventurer GTi mount and two ZWO cameras. Other mounts and cameras, and any
equipment plugged into a Linux PC, have not been tried. A night left alone, with nobody near, has not been proven.

> [!WARNING]
> An INDI server has no password: any computer on the same network can command the equipment while it runs. Use it only on a
> network you trust.

## Astrometry and Photometry

Where was the comet, how bright was it, and the report for the Minor Planet Center.

![Astrometry and Photometry: a night of a comet plate-solved, the comet found and marked, the residuals of the solution](images/astrometry-solved.jpg)

### Once: the configuration

Your MPC observatory code, the observer and measurer, the telescope and camera, the master calibration frames (and,
for a night without flats, a synthetic flat that takes the sky glow and the moonlight out of every frame), where
the Gaia stars come from (VizieR, ARI Heidelberg, ESA's Gaia archive or GAVO over the internet, the others asked when
one fails, each field downloaded once and kept, or catalog files on your computer), the plate solver (JustComets' own, ASTAP, or one then the other), the photometry settings and
the limits by which a report is graded.

### A session

1. **Open Directory**: the folder with the night's FITS frames, grouped into objects by their names. Frames
   compressed with fpack (`.fz`), as public archives such as that of the Las Cumbres Observatory give them, are read as
   they are.
2. **Calibrate / Plate Solve / Align**: every frame is calibrated, measured (stars, FWHM, background) and plate-solved
   against Gaia. The results go to a folder beside the frames: **your frames are never changed**. A second run does
   only what is not done yet. While it works, a window shows the step of every frame in progress, the time left, the
   results so far and the last frame done, and asks before it cancels.
3. **The known objects** in each frame, from the MPC's orbit files (and the MPC's candidates of the night): the object
   your frames are named after becomes the target by itself (or double-click another), and its ephemeris gives the viewer
   its predicted place and every measurement its O-C. They are listed brightest first, placed as seen from your site, each
   name colored by its kind - comet, asteroid, near-Earth object or unconfirmed candidate.

![The Objects tab: the comet found in the frame, with its magnitude, motion and place](images/astrometry-objects.jpg)

4. **Measure**: double-click the target in the viewer. The measurement snaps to the brightest point, fits its centroid
   and shows its profile, its position on the sky with the uncertainties, its FWHM, its signal-to-noise ratio and its
   O-C. **Accept** keeps it. A faint target is measured on a **stack** of frames, aligned on the target so that it
   stays sharp while the stars trail. An object that is in no list - a new one - is measured too, under a temporary
   designation of yours.

![A measurement: the centroid fit and the result](images/astrometry-measure.jpg)

5. **Check** the observations and the report quality, then **report** and **send**.

![The Observations tab: every accepted measurement, with its time, position, magnitude and O-C](images/astrometry-observations.jpg)

### Candidates of the confirmation pages

A candidate has no good orbit yet: it is faint, often fast, and not quite where the prediction puts it. JustComets finds
the candidates of the NEOCP and the PCCP in your frames and helps you to be sure of what you measure.

![A faint candidate, marked on a stack of 18 frames aligned on its motion](images/astrometry-candidate-stacked.jpg)

- **The uncertainty cloud** of a candidate is drawn over the frame. When nothing is at the predicted place, Ctrl+click
  (Cmd+click on a Mac) inside the cloud: the frames are stacked again along the variant orbit nearest to that point.
- **Check detection** stacks the same frames in three separate sets and shows in how many of them the object is found:
  a real one is in all three, a chance grouping of noise seldom is.
- **This is the target** gives a candidate that you found away from its predicted place its name, after a look for known
  asteroids and stars there.
- **Trails**: an object that moves too much in one exposure is measured as a line of its known motion, with its magnitude
  in an aperture of the same shape.
- **The clock**: for a fast object the error of the time can be larger than that of the position. The table says so, and
  the report tells it to the MPC.

![Check detection: the object found in three separate stacks, with its uncertainty cloud over the image](images/astrometry-detection.jpg)

### Photometry and FoCAs

Every measurement also gives the target's magnitude: in an aperture with the sky from a ring around it, against Gaia
stars of solar color in the same frame, in the R band. For a comet the aperture is a fixed size at the comet (10,000
km at first). For comets JustComets also measures the photometry of **FoCAs**, the method of the Spanish group
Cometas_Obs - magnitudes in boxes of 10 to 60 arcseconds and Afrho - and writes the session's FoCAs report.

![The Photometry tab after a comet was measured: the magnitude, the aperture and the comparison stars](images/astrometry-photometry.png)

### The rotation of an asteroid

An asteroid turns, and its brightness rises and falls as it turns. With an asteroid as the target, the tab
**Light curve** under the viewer shows its light curve; a button expands those tabs to the whole tab.

![The light curve of (154244) 2002 KL6 over three nights of two telescopes: the folded curve, the period spectrum, the nights and the result](images/tutorial-rotation-result.png)

*Frames: taken with the 0.4-m telescopes at Haleakala and Teide operated by Las Cumbres Observatory; CC BY-NC.*

1. **Measure this night**: the asteroid and the comparison stars are measured in every plate-solved frame of the
   night - one point per frame, or a few frames averaged into one point for a faint asteroid. The program chooses the
   comparison stars by itself among the Gaia stars of the field: of a color like the Sun's, in nearly every frame, not
   saturated or blended, never reached by the asteroid; a star that varies is dropped. Points with a star in the
   aperture, a lost centroid or a cloud are flagged.
2. **The study**: each night joins the asteroid's study, kept by the program, so that nights of other folders, weeks or
   months apart, make one curve; the frames are not needed again.
3. **Find period**: a curve is fitted at every trial period, the times corrected for the light's travel and the
   magnitudes reduced to the same distances and phase angle. The folded curve, the period spectrum and the nights side
   by side show the result; a click on the spectrum tries another period.
4. **How sure is it?** The period and the amplitude come with their errors and the evidence: how much of the turn
   the points cover, the other periods that fit almost as well, whether half and twice the period are excluded, and
   with three nights or more the period found with each night left out. From it the program suggests a quality code
   as the Lightcurve Database grades periods; the code you give is yours.
5. **Export**: the pictures of the curve, the spectrum and the nights and the line of the Minor Planet Bulletin's
   table, every point as CSV, and the nights as an ALCDEF file for the archive the Lightcurve Database reads. Other
   observers' ALCDEF files can be added to the study as nights of their own.

**Known period** shows the rotation period of JPL's Small-Body Database beside the result, only when you press it - and
never uses it to find the period. The page is made for one period of one asteroid: not for comets, binary asteroids or
asteroids that tumble. A tutorial in the help goes through the whole of it on public frames of Las Cumbres
Observatory, from the archive to the report.

![The Points panel: every point of a night with its flags, one selected in the list and on the curve](images/tutorial-rotation-points.png)

### Reports and sending to the MPC

**Report quality** grades a report before you send it: the scatter of the positions around a smooth motion, the O-C
against the ephemeris, a timing offset along the motion, the plate solutions and the photometric zero points - each
**Good**, **Check** or **Poor**, with notes on what to look at.

![The ADES report before it is saved or sent](images/astrometry-ades.png)

Reports in **ADES** (PSV or XML) or the older **80-column** format open in a preview first, and are saved beside the
night. **Send to MPC...** shows exactly what will be sent and where; only **Confirm send** sends it - to the MPC's test
service at first, which checks a report without keeping it, and to the production service when your reports are
right. Every send is recorded, and accepted observations are never sent twice by mistake.

![The confirmation before a report is sent](images/astrometry-send.png)

### Reports of candidates, and of your own discoveries

- **Batches**: the MPC wants candidates in messages of their own. The report is divided, each part with the kind of
  object and the key word the MPC asks for, and each sent by its own confirmation.
- **Before you send**, Report quality looks at how many positions each night has and how long they span, at what
  Check detection said of a stack, and at your O-C along and across the motion - with **Other stations**, beside those of
  the other observers of the same candidate. An error of your clock shows in a known asteroid of the same night.
- **Only what is good**: a saturated magnitude, or one with a star in it, is left out and the position sent; a stack that
  Check detection did not confirm is sent only after your yes.
- **A NEO candidate of your own**: an object that is in no list and moves like a near-Earth one can be sent as one, once
  it has three positions in one night and, when they were measured on stacks that follow it, Check detection found it.
- **The MPC's answer**: after a send to the production service, the table says what became of each observation: in
  process, on the confirmation page, identified with a designation, published. For an object that proves false or
  artificial the program says which of the MPC's codes withdraws it.

![The batch of the candidates, before it is sent](images/astrometry-send-batch.png)

![The column MPC: what became of each observation](images/astrometry-mpc-answer.png)

JustComets does not search your frames for unknown moving objects, and it computes no orbits: they come from the MPC and
JPL.

### Comparing stations

Your positions of an object compared with those other observatories reported to the MPC in the same weeks, each
against JPL Horizons for its own site: the difference is your own systematic offset - a timing error, a catalog
problem, or the way you measure a coma.

![The station comparison: your offset and every station's mean O-C](images/astrometry-stations.png)

### Also

- **The viewer**: zoom, 1:1, rotation, color, invert, false color and isophotes, the solution's stars and the known
  objects marked, frames that stay aligned on the stars or on the target, blinking, a display stretch that never
  changes a measurement; and, written over the image, what you are measuring - the target, single image, stack or
  blink, a check of your pick, warnings -, with north and east, a scale bar and the photometry aperture.
- **Annotated images** of an observation as JPG, PNG or TIFF, and **animated GIFs** of an object's observations,
  in the layout you choose - Classic, with boxes of data over the image, or JustComets, with the image left free and
  the data in a panel beside it - and with the parts you choose: the directions of the Sun, the motion and the tail, a
  scale bar in kilometres at the object, a coma profile, an orbit sketch (with Jupiter and Saturn when the object is
  near them or beyond), a sky overlay (the RA/Dec grid, the stars with their magnitudes, deep-sky objects, the other
  comets and asteroids of the field) and more.
- **The coma and the tail** of a comet measured on its image - the diameter, the length and the position angle -, and
  for an object that is not a known comet a report of its activity prepared for the MPC, sent when you confirm it.
- **Offline**: with the Gaia stars of a field kept, or with catalog files, plate solving and measuring need no internet.

![The annotated image in the JustComets layout, with the buttons of its parts](images/astrometry-parts-justcomets.jpg)

## Image Annotation

A picture of a comet or an asteroid made ready to share: bands under the image, above it or laid over it, with the
object's name, your equipment, the exact observation from your MPC report and the observing geometry, each in the
corner you choose; marks that point at the object,
enlarged details, the dust tail a comet should have, and the names of the sky around it. The result is a new JPG, PNG
or TIFF; the picture you open changes only when you choose to overwrite it.

![Image Annotation: the settings on the left, and on the right the picture as it will be exported, with its band](images/annotation-window.png)

### Annotating a picture

1. **Open image...**: a JPG, PNG, TIFF or BMP picture of the object.
2. **The observation**: choose your MPC report - from Astrometry and Photometry or from another program - and one of
   its observations. It gives the band its line of astrometry, the designation, the date and the observatory, which
   also suggest the name of the exported file (`c2099a1-20261012-950.jpg`). A picture can be annotated and exported
   without a report too.
3. **The name and the geometry**: the full name of the object is looked up online, and the distances from the Earth
   and the Sun, the elongation, the phase and the model magnitude at the time of the observation are fetched from the
   MPC or JPL Horizons. Both can be typed by hand instead, and what you type is never overwritten.
4. **The exposures**, a heading and any text of your own.
5. **Your equipment**: three lines - telescope and camera; orientation, scale and binning; observer, place and
   observatory - and a credit line, kept with the look of the bands as a **preset** for each setup, or taken from the
   report's header.
6. **The look** of the bands, the marks and the details, then **Export...** as JPG, PNG or TIFF - or
   **Overwrite image...**, which asks first.

![The Astrometry tab: the MPC report and its observations, one chosen for the band](images/annotation-astrometry.png)

### Marks, details and the band

- **Object marks**: click the object, and lines point at it - horizontal, vertical or a cross - leaving a gap around
  it, with a text if you want one.
- **Detail windows**: drag over a detail, and it appears enlarged in a corner of the picture with its own zoom - also
  in **false color** or with **isophotes**, the contours of equal brightness that show the shape of a coma.
- **Image adjustments**: brightness, contrast, saturation and color balance of the picture itself, without touching
  the band, the marks or the details.
- **The bands**: seven sets of texts - object, exposures, equipment, credit, astrometry (as the MPC record, or
  readable), observing geometry, notes -, each in one of four corners, in the order and size you choose; a band under
  the picture and one above it, each outside the picture or laid over it at an opacity; the picture turned or mirrored.
  A line too long for its corner is never cut silently: the export asks first.

![The object at the top right, in a band over the picture; the astrometry readable and a credit line](images/annotation-layout.png)

![The Equipment tab: the three lines of the band, kept as a preset](images/annotation-equipment.png)

### The dust tail of a comet

Where the dust of the comet should be, drawn over your picture from the comet's orbit after the model of Finson and
Probstein:

- **Syndynes**: the lines of dust of one grain size, released over the last days - where the tail follows one, it
  is made of grains of that size.
- **Synchrones**: the lines of dust of every size released on one day - a streak along one is an outburst of that
  day.
- **Directions**: north and east, the direction away from the Sun (where an ion tail points) and the comet's path
  behind it, with their position angles.

The picture's plate solution puts the lines in place: pictures exported by Astrometry and Photometry, by Image
Processing and by Image Annotation keep it in the file (AVM metadata, which other astronomy programs read too), and
a picture without it is plate-solved against Gaia stars. The manual explains the model with a diagram.

![Comet 10P/Tempel 2 with its syndynes, synchrones and directions](images/annotation-dust-10p.jpg)

### The sky over your picture

With the same plate solution, the **sky overlay** names what your picture shows, each part with its own tick box:

- a **grid** of right ascension and declination, its spacing automatic or chosen;
- the **stars** to magnitude 8, with their names and magnitudes;
- the **deep-sky objects** of Messier, Caldwell, NGC and IC, with their numbers;
- the **constellations** - lines, names and borders -, the **ecliptic** and the **planets**;
- the other **comets** and the **asteroids** of the field at the moment of your observation, from the MPC's orbit files.

Labels move around their marks to keep clear of each other, of the comet and of the dust tail model, and you choose how
many there are at most, their size and their colors.

![A made-up wide picture in Leo and Cancer with the sky overlay](images/annotation-sky-wide.jpg)

**Sessions** keep everything of an annotation - the paths, the object, the observation, the geometry and every
setting - and open again without the internet; the fields remember the values you used last.

## Image Processing

From the frames of a night to a finished picture, as a **network of nodes**: each step is a node, the nodes are linked
into a network you see and change as a whole, and the network keeps the recipe, not only the result. A node never
changes the files it reads, and every step can be changed again later.

![The Image Processing tab: the actions, the nodes, the viewer, the parameters and the network](images/imaging-tab.jpg)

### Working in the tab

- **Panels** you arrange as you like - actions, nodes, viewer, parameters, network, in any number - and keep as named
  layouts.
- **The network editor**: drag nodes in, link them pin to pin, copy, paste, bypass, freeze, group in frames, notes; a
  thumbnail of every node's result; undo of every change. Put nodes that belong together into a **subnetwork**, one node
  you open with a double click, and choose which of their settings it shows on the outside.
- **Custom nodes**: save a subnetwork under a name and it is in the list of the nodes, for every project, to share as a
  file. **Calibration**, **Deep-sky stack** and **Comet stack** come ready-made.
- **The viewer** shows the result of the node you choose: an automatic or manual display stretch that never changes
  the image, a readout of every channel (and the sky position on a plate-solved image), a grid of the sky, the stars a
  node found, a mask over its image, and the marks and shapes a node lets you draw.
- **Proxies and a cache**: a smaller copy is shown at once while you change a setting and the full result follows;
  results are kept in a cache on disk, so only what changed is worked out again; a subset of a long sequence makes
  trials quick.
- **Projects** keep the network with its settings, with an autosave copy every five minutes; **Render** writes the
  outputs.

![The network of a workflow: from the frames to the finished picture](images/imaging-network.jpg)

### Templates

Start from a ready-made network - **one-shot color**, **comet**, **mono LRGB** or **narrowband** - with only the
branches of the calibration frames you have, then change it as you like. Groups of nodes of your own are kept as
templates for every project.

![The Templates window: the starter networks and a saved template](images/imaging-templates.png)

### The nodes

| Family | Nodes |
| --- | --- |
| Input and output | File input (FITS - also compressed with fpack, `.fz` -, TIFF, PNG, JPG: files, lists, folders with a pattern, filtered by filter, frame type, exposure, night or any header card), File output, Frame pick, Sequence merge |
| Calibration | Master frame, Calibrate, Cosmetic correction, Debayer (VNG, bilinear, superpixel) |
| Registration | Star detection, Subframe measure and Subframe select (FWHM, roundness, background, noise, SNR, with a plot and a table), Star alignment (also after a meridian flip), Plate solve, Comet alignment (by two marks, an ephemeris, or a rate and a position angle) |
| Integration | Integrate (normalization, weights, rejection: min/max, percentile, sigma, winsorized sigma, linear fit, ESD; local normalization), Comet integration, Drizzle, Mosaic (two to six plate-solved panels) |
| Background and color | Background extraction, Background neutralization, Color calibration (by the stars, a region, or photometrically with Gaia) |
| Tone and color | Stretch (midtones transfer, arcsinh, generalized hyperbolic, histogram equalization), Histogram, Curves, Color correction |
| Detail | Noise reduction (multiscale or total variation), Deconvolution, Local contrast |
| Masks | Star mask, Range mask, Shape mask (shapes you draw), Brush mask (painted), Morphology, Star reduction |
| Composition and utility | Blend (ten modes), LRGB combine, Narrowband combine (SHO, HOO and other palettes), Comet portrait, Comet gas and dust, Geometry, Data transform, Channel extract and combine, Pixel math |
| External tools | RC Astro BlurXTerminator, NoiseXTerminator and StarXTerminator, run through your own licensed copy of RC Astro's tools |

Every processing node has a mask input, so that it works only where the mask is white.

![The plot and the table of Subframe measure: every frame's numbers, with the frames left out](images/imaging-subframes.png)

### Comets

**Comet alignment** holds a comet or an asteroid still through a sequence - by two marks you put on it in the viewer,
by an ephemeris, or by a rate and a position angle - and **Comet integration** then gives the comet without the stars,
the stars without the comet, and the two together. It combines the frames in turns on the stars and on the comet, each
time with the other taken out, so it also works when the comet moves too little between the frames for rejection to
clear the star trails. **Comet portrait** then joins the two into one picture: the comet smoothed and stretched hard
to show its coma and its tail, with its colors kept, the stars gently so that they keep theirs and stay small, both
with the white of the stars, and the stars made narrower if you like. **Comet gas and dust** shows the gas and the
dust of the comet apart: the gas glows green in the Swan bands of C2, the dust reflects sunlight, so with the color
of sunlight through your camera - from the Gaia stars of the field - the node gives a map of the gas in green and
the dust in orange-red, and each of them as an image of its own.

![Comet alignment: a mark on the comet in the last frame](images/imaging-comet-marks.jpg)

![Comet integration: the stars without the comet (left) and the comet without the stars (right)](images/imaging-comet-stacks.jpg)

### Background, masks and local work

![Background extraction: its samples over the integrated image](images/imaging-background.jpg)

![A star mask shown over the image it was made from](images/imaging-mask.jpg)

### Long sequences

Frames are read as they are needed and results are kept on disk, so a sequence may be much larger than the memory of
the computer: 200 color frames of 11.7 megapixels are calibrated, measured, aligned and integrated in about seven
minutes on an 8-core PC. The threads, the memory and the size of the cache are yours to set.

## The whole program

- **Help in the program**, in every language of the program: a user's manual, a reference of every control and every
  node, step by step tutorials (a first plan, a first position, a first frame and a
  night run on simulators, a night of comets for N.I.N.A., comet astrometry to the
  MPC, a near-Earth candidate planned, observed, measured and reported, an object of your own discovery,
  the rotation of an asteroid observed and measured, an
  annotated comet image, a comet picture, a deep-sky picture, LRGB and narrowband; and, for the Observatory Control
  Center, your first rig, guiding, autofocus, a sky scan, polar alignment, a meridian flip and a first night left alone)
  and a glossary, with numbered
  pictures and diagrams.
  **F1** or the **?** of a window opens the entry of what is under the mouse.
- **Languages**: English and Spanish.
- **Object lists** color each name by its kind - comets, asteroids, near-Earth objects, unconfirmed candidates - with a
  legend beside them.
- **Looks**: dark, light, or the one of your system.

![The Settings window: the look and the language](images/settings-window.png)

- **Backup**: every setting and preset of every module in one file, to bring back after a broken disk or on another
  computer; the program also keeps backups of its own before a restore and at a new version.
- **Updates**: a button says whether there is a newer version and what is new in it, and opens its download page. It asks
  GitHub only when you press it; the program downloads and installs nothing by itself.
- **Privacy**: no account, no statistics, no tracking, no automatic update check. Public services are asked only for
  what a feature needs - a designation, an observatory code, a time, a field of the sky - and images and file names
  are never sent; your telescope and detector are named only in a report to the Minor Planet Center that you confirm. The Observatory Control Center commands your equipment over your own network only.
- **Free**: freeware for any lawful use, on any number of computers ([LICENSE.txt](LICENSE.txt), in Spanish [LICENSE-es.txt](LICENSE-es.txt)).

## What JustComets needs

- Windows 10 or 11 (64-bit); a Mac with Apple silicon and macOS 14 or later; a 64-bit PC with a Linux desktop (glibc 2.28
  or newer); or a Raspberry Pi 5 with the desktop of Raspberry Pi OS 64-bit, based on Debian 13 or later.
- An internet connection for the positions of the planner, the ephemerides, the Gaia stars of a new field and sending
  reports; much of the rest works offline.
- For the Observatory Control Center: a Raspberry Pi 5 or a Linux PC at the telescope, [INDI](https://indilib.org) 2.2 with
  the drivers of your equipment, a mount and a camera. ASTAP with a star database solves without internet there.
- Optional: [ASTAP](https://www.hnsky.org/astap.htm) as a second plate solver; RC Astro's tools for the three RC Astro
  nodes (they do not exist for the Raspberry Pi); Tailscale, with an account of yours, to see the night on a phone.

[Download JustComets](../../releases) &nbsp;&middot;&nbsp; [Back to the front page](README.md)
