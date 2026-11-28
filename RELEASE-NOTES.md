# JustComets release notes

What is new in each version of JustComets, newest first. The same notes are in the program's help
(**Documentation**, **Release notes**). The files of every version are on the [releases page](../../releases);
what JustComets does is in [the tour of its features](FEATURES.md).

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
