# A tour of JustComets

What JustComets does and how you work with it, module by module - enough to know whether it is the program for you
without installing it. Every picture was made by the program itself, from made-up objects and made-up nights. Inside
the program, the **Documentation** tab has the whole user's manual, a reference of every control and node, tutorials
and a glossary.

[Back to the front page](README.md) &nbsp;&middot;&nbsp; [Release notes](RELEASE-NOTES.md) &nbsp;&middot;&nbsp;
[Download](../../releases)

**Contents**

- [A night with JustComets](#a-night-with-justcomets)
- [Observation Planner](#observation-planner)
- [Astrometry and Photometry](#astrometry-and-photometry)
- [Image Annotation](#image-annotation)
- [Image Processing](#image-processing)
- [The whole program](#the-whole-program)
- [What JustComets needs](#what-justcomets-needs)

For observers of near-Earth objects: [finding and planning them](#near-earth-objects-and-candidates),
[measuring them](#candidates-of-the-confirmation-pages) and
[reporting them](#reports-of-candidates-and-of-your-own-discoveries).

## A night with JustComets

JustComets has one module for each part of a night of comet and asteroid observing. Each is a tab of the main window,
and each works on its own: use the ones you need beside the programs you already have.

| Before the night | At the telescope | After the night |
| --- | --- | --- |
| **Observation Planner**: which targets, when and for how long; the plan exported for your capture program. | Your capture program (N.I.N.A., KStars/Ekos, CCDCommander, the ASIAIR) runs the plan. | **Astrometry and Photometry**: positions and magnitudes, the report to the MPC. **Image Processing**: the picture. **Image Annotation**: the picture with its observation, to share. |

The modules hand things on through files you keep: the plan file of the planner, the FITS frames of the night, the
reports and the pictures - the MPC report of Astrometry and Photometry, for example, gives Image Annotation its
observation.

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
   provisional designations, names - or picked from lists: the comets of Seiichi Yoshida's weekly page (aerith.net),
   the MPC's possible comets, the newest comets, catalogs of all asteroids, all comets and near-Earth asteroids,
   filtered by magnitude and by whether they rise at your site, and the comets that COBS (the Comet Observation
   Database, cobs.si) lists as observable tonight and observed lately, with their observed brightness.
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
got or with all of them downloaded in one go, becomes a PDF to print or to share; every image carries its credit, and
none of them is for commercial use.

**Auto exposure** sets the exposure time of each target from its motion - the longest in which it moves no more than
a part of a star's size on your sensor, between a shortest and a longest exposure and in steps of your choice.

### Finding targets

The planner opens on the tab **Find targets**: choose comets, near-Earth objects or asteroids, choose a list, and see what
each object does over your site tonight - whether and for how long it is up in the dark, its best altitude and when, how
far from the Moon - before you put it into your plan.

![Find targets: a list of comets, with the altitude of the selected one through the night](images/planner-find-comets.png)

Comets come from Seiichi Yoshida's weekly page (aerith.net), from COBS, the Comet Observation Database, with their observed
brightness, from the Minor Planet Center's newest comets and from its file of all comet orbits; asteroids and near-Earth
asteroids from its files too. The lists read last stay on your computer for a night without the internet.

### Near-Earth objects and candidates

The same tab answers the question of an observer who follows up new discoveries: what is worth observing
from here tonight, and can my telescope do it?

![Find targets: the candidates of a confirmation page, the verdict for the telescope, and where the selected one may be](images/planner-find.png)

It reads five more lists when you ask for them:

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
- **Into the plan.** Add the ones you choose: their exposure follows their motion, and a block warns when the object
  crosses too much of the field or when one field does not hold its uncertainty. **Add and plan in a free gap** takes in
  an object that turns up during the night without moving any other block.
- **During the night.** Leave the tab open with its automatic refresh on: **Changes** says what is new, what got new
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
| ZWO ASIAIR targets | The ASIAIR app | The targets and their positions, to paste into its plan. |
| ASCII table | Reading, printing | The rules, the blocks and the targets left out. |

Positions are J2000 at the start of each block (at its middle for the ASIAIR); each export asks for the time zone of
the computer that will run it and shows the first block on its clock.

## Astrometry and Photometry

Where was the comet, how bright was it, and the report for the Minor Planet Center.

![Astrometry and Photometry: a night of a comet plate-solved, the comet found and marked, the residuals of the solution](images/astrometry-solved.jpg)

### Once: the configuration

Your MPC observatory code, the observer and measurer, the telescope and camera, the master calibration frames, where
the Gaia stars come from (VizieR or ARI Heidelberg over the internet, each field downloaded once and kept, or catalog
files on your computer), the plate solver (JustComets' own, ASTAP, or one then the other), the photometry settings and
the limits by which a report is graded.

### A session

1. **Open Directory**: the folder with the night's FITS frames, grouped into objects by their names.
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
  the other observers of the same candidate, which can show an error of your clock.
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
  in the layout you choose - boxes of data over the image, or JustComets, with the image left free and the data in a
  panel beside it - and with the parts you choose: the directions of the Sun, the motion and the tail, a scale bar in
  kilometres at the object, a coma profile, an orbit sketch and more.
- **The coma and the tail** of a comet measured on its image - the diameter, the length and the position angle -, and
  for an object that is not a known comet a report of its activity prepared for the MPC, sent when you confirm it.
- **Offline**: with the Gaia stars of a field kept, or with catalog files, plate solving and measuring need no internet.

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
  thumbnail of every node's result; undo of every change.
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
| Input and output | File input (FITS, TIFF, PNG, JPG: files, lists, folders with a pattern, filtered by filter, frame type, exposure, night or any header card), File output, Frame pick, Sequence merge |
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
  node, tutorials (comet astrometry to the MPC, a near-Earth candidate planned, measured and reported, an annotated comet
  image, Image Processing basics, a deep-sky picture, LRGB and narrowband) and a glossary.
  **F1** or the **?** of a window opens the entry of what is under the mouse.
- **Languages**: English and Spanish.
- **Object lists** color each name by its kind - comets, asteroids, near-Earth objects, unconfirmed candidates - with a
  legend beside them.
- **Looks**: dark, light, or the one of your system.

![The Settings window: the look and the language](images/settings-window.png)

- **Updates**: a button says whether there is a newer version and what is new in it, and opens its download page. It asks
  GitHub only when you press it; the program downloads and installs nothing by itself.
- **Privacy**: no account, no statistics, no tracking, no automatic update check. Public services are asked only for
  what a feature needs - a designation, an observatory code, a time, a field of the sky - and images, file names and
  equipment data are never sent.
- **Free**: freeware for any lawful use, on any number of computers ([LICENSE.txt](LICENSE.txt)).

## What JustComets needs

- Windows 10 or 11 (64-bit), a Mac with Apple silicon and macOS 14 or later, or a 64-bit PC with a Linux desktop
  (glibc 2.28 or newer).
- An internet connection for the positions of the planner, the ephemerides, the Gaia stars of a new field and sending
  reports; much of the rest works offline.
- Optional: [ASTAP](https://www.hnsky.org/astap.htm) as a second plate solver; RC Astro's tools for the three RC Astro
  nodes.

[Download JustComets](../../releases) &nbsp;&middot;&nbsp; [Back to the front page](README.md)
