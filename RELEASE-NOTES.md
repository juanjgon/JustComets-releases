# JustComets release notes

What is new in each version of JustComets, newest first. The same notes are in the program's help
(**Documentation**, **Release notes**). The files of every version are on the [releases page](../../releases);
what JustComets does is in [the tour of its features](FEATURES.md).

## 2026.12.0 (beta)

Released on 2026-12-03.

**Headlines**

- **Conjunctions** in the Observation Planner: when the comets pass close to deep-sky objects, planets and each other in the coming months, found in seconds, each with an image of the sky behind it, and written as a PDF.
- **Observing report** in the Observation Planner: the planned night as a PDF for visual observers, with finder charts, comparison stars and an ICQ observation form for each object.
- **Exposure from motion** in the Observation Planner: each target's exposure time set from how fast it moves, your stars' size and your image scale.
- **More time for fainter objects** in the Observation Planner: the slot of each target as long as its magnitude asks for.
- **Comets observed lately, from COBS** in the Observation Planner: tonight's observable comets with their observed brightness, as an import list.
- **Sky overlay** in Image Annotation: a coordinate grid, stars, deep-sky objects, constellations, planets, comets and asteroids named over your picture.

**New**

- **Settings**: choose which tooltips the program shows - all, those of buttons, tick boxes and tabs only, or none - and after how long (see Tooltips).
- A splash screen with a picture of a comet while JustComets starts; a click closes it, and **Settings** switches it off (see Splash screen).
- **Updates**, a button beside **About and Licensing**: it says whether there is a newer version of JustComets and what is new in it, and opens its download page. It asks GitHub only when you press it (see New versions).
- **Astrometry and Photometry**: frames without a position or a scale in their header (such as CCDSoft's frames of SBIG cameras) are plate-solved too, starting from the predicted place of the object that names their group, with the scale found by itself.
- **Astrometry and Photometry**: without an MPC observatory code, the ephemerides of your targets are asked for your own site (**Own site...** in the Configuration) instead of the center of the Earth.
- **Astrometry and Photometry**: the viewer says over the image what you are measuring - the target in large letters, whether it is a single image, a stack or a blink, a check of your pick against the predicted position, and warnings in orange (not plate solved, target trailed, approximate ephemeris...) -, with north and east, a scale bar, the photometry aperture and a mark on every observation already accepted; **Info** switches it off (see What the viewer tells you).
- **Astrometry and Photometry**: the object you chose at the left becomes the target by itself once it is found in the frame - no double-click in the Objects list; **Choose the target automatically** in the Configuration switches it off (see Choosing the target).
- **Astrometry and Photometry**: **Refresh** reads the working folder again and takes in the frames that arrived since - from a night that is still going on -, calibrating and plate solving them at once; what was done before stays (see The steps).
- **Astrometry and Photometry**: choose what is drawn over the annotated image - the reticle, the target square, each box of data, the compass and the enlarged view - with the buttons that **Parts** opens beside it; the exported images and GIFs draw the same (see The parts of the annotated image).
- **Observation Planner**: two new columns say what each target passes close to tonight - deep-sky objects, planets and other comets - and which stars of magnitude 8 or brighter it passes within 1' of during its block; the new **Conjunctions** window finds the conjunctions of the comets with deep-sky objects, the planets and each other over the coming months, shows the comet's path and the object over an image of the sky (the Digitized Sky Survey, downloaded only when you ask for it), and writes the table and those pictures as a PDF (see Conjunctions).
- **Observation Planner**: the new **Report** window writes the planned night as a PDF for visual observers - a data list of one or a few pages, or a full report with a page for each object: finder charts with stars to magnitude 12 (Gaia DR3), the night's track with a mark for each hour, comparison stars with their V magnitudes, an ephemeris with the tail's directions, the constellation, and an ICQ / COBS observation form; bold and clear to read under a red lamp (see The observing report).
- **Observation Planner**: the new **Exposure from motion** window (**Auto exposure**) sets each target's exposure time from its motion, so that it moves no more than a part of a star's size in one frame, between a shortest and a longest exposure and in steps (see Exposure from motion).
- **Observation Planner**: the N.I.N.A. export can also write tonight's comets as targets for N.I.N.A.'s Targets panel, give a block a filter of its own, connect and disconnect the equipment, and add N.I.N.A.'s autofocus triggers; the help says which file pattern to set in N.I.N.A. so that the frames come back grouped by comet (see N.I.N.A.).
- **Observation Planner**: observers without an MPC observatory code can plan from their own site, given by its longitude, latitude and altitude (**Own site...**).
- **Observation Planner**: **More time for fainter objects** (Additional Constraints, **Magnitude**) gives each target a slot by its magnitude - the minimum time up to one magnitude, the maximum from another, in proportion between them - without leaving a target out.
- **Observation Planner**: two new import sources, **COBS observed comets** (last 30 days, last year), list the comets that can be observed from your site tonight and were observed lately, with the magnitude that COBS, the Comet Observation Database, works out from its observers' estimates (see Comets observed lately: COBS).
- **Observation Planner**: choose the columns of the target table - right-click the table and open **Table settings...** to show and hide columns, and drag a column by its title to move it; the layout is kept (see Choosing the columns).
- **Image Annotation**: **Overwrite image...** writes the annotations over the picture that is open, after asking (see Overwriting the picture), and **Export...** can write PNG too.
- **Image Annotation**: the **Sky overlay** (**Graphics** tab) names what your picture shows, each part with its own tick box: a grid of right ascension and declination, the brighter stars with their names and magnitudes, Messier, Caldwell, NGC and IC objects, the constellations, the ecliptic, the planets, and the other comets and the asteroids of the field (see The sky overlay).

**Changed**

- **Gaia stars**, wherever the program downloads them, are asked of VizieR and ARI Heidelberg at the same time, and the first answer is used: a service that is down no longer holds up plate solving. The same request as before - a place on the sky and a radius - now goes to both services each time. A service has 90 seconds to answer. The progress window of **Calibrate / Plate Solve / Align** says which services are asked and which one answered.
- **Tooltips** wait two seconds before they appear (it was under one), and a tooltip is shown once while the cursor stays in its control instead of after every movement (see Tooltips).
- Each module tab has an icon beside its name. In a window too narrow for the tabs, the buttons at their right (**About and Licensing**, **Settings**...) show only their icons.
- **Image Annotation**: **Export...** opens a window for the folder, the name and the kind of file, and needs only a picture: an observation just suggests the name.
- **Image Annotation**: a band without any text is left out while **Grow band to fit text height** is on; before, pictures had an empty one. A saved session without band texts exports without it too.
- **Image Annotation**: plate solving that failed for the dust tail model is tried again when you select an observation elsewhere on the sky.
- **Observation Planner**: the tick box **Prioritize by magnitude** of Additional Constraints is now the choice **Brighter objects first** of the new list **Rule**; presets and sessions that had it ticked open with that choice. The window's options are now in the frames **Moon**, **Magnitude** and **Misc**, and **Use imported magnitudes for ranking** is now **Use imported magnitudes**.
- **Astrometry and Photometry**: the buttons at the right are in frames - **View**, **Image**, **Show**, **Export**, **Edit** -, and a new button in **Image** chooses whether **Color**, **Invert**, **False** and **Iso** act on the annotated image's photo, its enlarged view or both (see The photo and the enlarged view apart).
- **Astrometry and Photometry**: the viewer and the Observations table say in a corner what the mouse does there.

**Fixed**

- **Astrometry and Photometry**: frames named by CCDSoft (SBIG cameras), such as `78P.00000001.FIT`, are grouped into one object (`78P`) instead of one object per frame.
- **Astrometry and Photometry**: the columns of the tables keep the widths you give them. Before, **Exclude** and every other change of an observation reset them.
- **Observation Planner**: sequences exported for N.I.N.A. now load completely. N.I.N.A. showed the light frames of every block as an unknown instruction, so that no frame would have been taken, and did not show the meridian flip trigger, which is now on each target. Export the night again with this version.
- **Observation Planner**: the tab no longer has a scroll bar at its side in a window in which it fits, as in a maximized one: the table and the graph are made lower first.

## 2026.11.1 (beta)

Released on 2026-11-28.

**New**

- **Image Annotation**: a dust tail model - syndynes, synchrones and the directions of the Sun and of the comet's motion - drawn over the picture from the comet's orbit; TIFF pictures opened and exported, keeping the picture's plate solution in the file (AVM).
- **Astrometry and Photometry**: the exported annotated image keeps its plate solution in the file (AVM metadata).
- **Image Processing**: File output keeps an image's plate solution in its TIFF, PNG or JPG file (AVM metadata).
- Every list of objects colors the names by kind, with a legend beside it: comets green, asteroids blue, candidates (PCCP, NEOCP) purple.
- **Observation Planner**: an **artificial horizon** - a line of azimuth and altitude points, drawn in the new
  window **Horizons** or read from the horizon file of N.I.N.A. - shows in the graph when a target is hidden
  (see The visible horizon).
- **Observation Planner**: a **Sky chart** tab with the sky of the night, the visible horizon over it and the path
  of the selected target, which it zooms to and follows along the time slider; buttons under its clock turn and
  mirror it (see The sky chart).
- **Observation Planner**: **Visible horizon**, an optional constraint: a target gets a block only
  while the visible horizon lets it be seen.
- The release notes of a new version open by themselves the first time it starts after an update, once.
- The views you work in with the mouse say in a corner what it does there - drag, wheel, click. Over an image the
  note goes away once you have zoomed or moved it.
- **Astrometry and Photometry**: **Calibrate / Plate Solve / Align** and **Reprocess** show their progress in a
  window - the objects, the frames, what is being done with each frame, the time left, the results so far and the
  last frame done - with a Cancel that asks first.
- **Comet portrait**, a node of Image Processing: the comet and the stars of Comet integration as one picture, each
  stretched in its own way. The Comet starter network ends with it
  (see Image Processing basics).
- **Comet gas and dust**, a node of Image Processing: the gas (green) and the dust (orange-red) of a comet apart,
  from a color camera's frames, with the color of sunlight from the Gaia stars. The Comet starter network has it too.

**Changed**

- **Image Processing**: Plate solve put its solution one pixel off; a project solved before is solved again, and its grid, colors from Gaia and comet positions move by that pixel.
- **Astrometry and Photometry**: the objects in the frame are listed by magnitude, the brightest first.
- **Observation Planner**: **Show sky map** is now **Show visible horizon**, and its **Options...** is
  **Horizons...**. A sky map chosen before stays in use. The graph of the night is now inside each tab, and
  **Slew/settle gap** is in **Additional Constraints**.
- **Comet integration**: **Doubt under stars** starts at 1 (0.25 before). A project that still had 0.25 opens with
  1, so its images can come out a little different.

**Fixed**

- **Linux**: the AppImage did not offer its entry in the applications menu at its first start.
- **Comet integration** left dark marks beside stars when their width changed during the night.

## 2026.11.0 (beta)

Released on 2026-11-25. The first public release of JustComets.

- **Observation Planner**: finds the comets and asteroids worth observing tonight - typed in, or imported from lists
  of candidates - fetches their ephemerides from the MPC or JPL Horizons, and gives each a block of the night within
  your horizon, the twilight, the Moon and the meridian limits of your mount. The plan can be changed by hand and
  exported for N.I.N.A.'s Advanced Sequencer, KStars/Ekos, CCDCommander and the ZWO ASIAIR (see
  A night of comets for N.I.N.A.).
- **Astrometry and Photometry**: calibrates and plate-solves the frames of a night against Gaia, stacks them on the
  stars or on the moving target, measures positions and magnitudes - with the FoCAs photometry of comets - and
  prepares the report for the Minor Planet Center, in ADES or in 80 columns, with a check of its quality before you
  send it (see Comet astrometry to the MPC).
- **Image Annotation**: adds to a picture of a comet a band with its name, your equipment, the observation from your
  MPC report and the observing geometry, marks the comet, enlarges details of its coma - also with isophotes - and
  exports the JPG (see An annotated comet image).
- **Image Processing**: the whole way from the frames of a night to a finished picture, in nodes that you link and
  can change at any time: calibration, alignment on the stars or on a comet, integration, Drizzle and Mosaic,
  background, color, stretch, curves, noise reduction, deconvolution, masks and Pixel math. **Templates...** starts
  from a ready-made workflow (one-shot color, comet, mono LRGB, narrowband), and **Comet integration** gives the comet
  without the stars and the stars without the comet (see Image Processing basics).
- **For Windows, Linux and macOS**: a setup for Windows 10 and 11, an AppImage for 64-bit PC Linux desktops and a
  disk image for Macs with Apple silicon (see Getting started).
- **In English and Spanish**: the program and its help - the user's manual, the tutorials, the reference of every
  control and the glossary. F1 opens the page about what is under the mouse.
- Questions, bug reports and ideas: info@cieloprofundo.net (see Questions, bug reports and ideas).
