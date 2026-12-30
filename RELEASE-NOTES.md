# JustComets release notes

What is new in each version of JustComets, newest first. The same notes are in the program's help
(**Documentation**, **Release notes**). The files of every version are on the [releases page](../../releases);
what JustComets does is in [the tour of its features](FEATURES.md).

## 2026.12.3 (beta)

Released on 2026-12-30.

**Headlines**

- **Guiding on several stars at the same time**, in the Observatory Control Center (see One guide star, or several).
- **The night on your phone**: a page with the state of the night, its frames, the guiding and the focus, wherever you are (see The night on a phone).
- **A camera rotator and a sky quality meter (SQM)**, in the Observatory Control Center (see The camera rotator and The sky quality meter).
- **Frame a comet with its tails**: your camera's field over the sky and a simulated comet, and its center in the plan (see Framing).
- **A page about any comet or asteroid**, with its orbit in motion (see Object pages).
- **The Moon, month by month**, and the dark hours of every night of a year (see The Moon).
- **The planets**: their night, the events of Jupiter's moons, and planets in your plan (see The planets).
- **Subnetworks and custom nodes**: several nodes of Image Processing as one, with the settings you choose on the outside, saved under a name for every project (see Custom nodes).

**New**

- **Observatory Control Center**: the guider can follow several stars at once, with **Stars** in the Guiding options: part of what the air does to each star averages out, with three or more a star that jumps does not move the mount, and guiding goes on while one star is left. Off at first, and not yet tried under a real sky (see One guide star, or several).
- **Observatory Control Center**: a page for your phone shows the night while it runs - the block and the exposure under way, how high the targets are, the saved frames in full size, the guiding, the curves of the autofocus runs and what happened. It only shows: nothing can be changed or stopped from it. It reaches the phone through Tailscale, a private network between your own devices, and nothing is sent to a website. Off at first (see the tutorial).
- **Observatory Control Center**: a dither can go along right ascension only, with **RA only** beside its size in the Guiding options, for a mount with much play in its declination gear. At first it goes in any direction, as before (see Dithering).
- **Observatory Control Center**: a rotator turns the camera to an angle on the sky, by hand or for each target of a night plan, and its angles are in the header of every saved frame. Tried with INDI's simulator only (see The camera rotator).
- **Observatory Control Center**: the reading of a Unihedron SQM, on the network or on USB, is shown under the images and on the phone page, written into every saved frame, and drawn in **Night statistics**. Tried with INDI's simulator only (see The sky quality meter).
- **Observatory Control Center**: **Live Stacking** keeps up with short frames: only the first is plate solved, and the others are laid on it by their stars. **Leave out poor frames** has three levels, against wind, guiding errors and clouds, and **Weight frames by quality** lets the sharper and cleaner frames count for more. Not yet tried under a real sky (see Poor frames).
- **Observation Planner**: **Framing** shows the field of your camera over the stars or an image of the sky, with the coma and tails of an average comet - a guide, not a prediction. Move and turn the field: its center follows the comet or stays in place, and goes into the plan, every export and the night plan. The pictures of **Conjunctions** can show the same tails (see Framing).
- **Observation Planner**: **Object page...**, in the right-click menus of the target table and of **Find targets**, shows what JPL knows of a comet or an asteroid, the introduction of its Wikipedia article and its orbit, which you turn and move in time (see Object pages).
- **Observation Planner**: the tab **Moon** has the Moon of each night of a month, the dark hours of 12 months, and **Plan this night** (see The Moon).
- **Observation Planner**: the tab **Planets** has the altitudes of all the planets through the night, the events of Jupiter's moons for up to 30 days, the Great Red Spot, Saturn's rings and the next oppositions; **Add to the plan** makes a planet a target (see The planets).
- **Tutorials**: a comet from its page to a framed target, and the Moon and the planets.
- **Image Processing**: **Shift+C** puts the selected nodes into a subnetwork, one node with inputs and outputs of its own, and the picture stays the same. Go inside with a double click and out with **U**; bypass, freeze, copy and mask it as one node, and put subnetworks inside each other. **Show on the subnetwork**, in the right-click menu of a setting inside, puts it on the outside; **Design** arranges these settings, and one can move several inside through small formulas. Earlier versions of JustComets cannot open a project with a subnetwork (see Subnetworks).
- **Image Processing**: save a subnetwork as a **custom node** and it is in the list of the nodes, for every project. Three come with the program: **Calibration**, **Deep-sky stack** and **Comet stack**. Their contents are locked until you allow editing; a copy with a later revision to be had shows an arrow, and **Update** brings it there. Export one to share it (see Custom nodes).

**Changed**

- **Observatory Control Center**: **Live Stacking** now leaves out more frames, also with the profiles you have: those whose stars are 1.3 times as wide or as drawn out as before, or 30% fainter; before, only those with stars twice as wide. It also weights the frames by their quality. For stacks as before choose **Only very poor** and switch **Weight frames by quality** off.
- **Observatory Control Center**: when the guide star takes too long to settle in a night, the frames go on as soon as the guiding is good again; before, the night always waited the whole time of **Try again after** and centered the target again. After a meridian flip they go on too when the error is small enough; before, the block ended (see Guiding that takes too long).
- **Observatory Control Center**: when `justcomets-autostart stop` or the system tells JustComets to end, on Linux and the Raspberry Pi, it stops the mount first and asks nothing; before, the mount could go on tracking. Stop or park it yourself before you log out or shut the computer down (see When the system ends JustComets).
- **Observation Planner**: the planets are placed to a few arcseconds in every sky chart, list and overlay of the program; before, Jupiter and Saturn could be some minutes of arc off.
- **Observation Planner**: earlier versions of JustComets refuse a night plan in which a target has a camera center of its own; they open such a session, without the center.
- **Image Processing**: two File outputs that would write the same file in one **Render all** write nothing, and the status line names both; before, one file replaced the other without a word. An old project with two such outputs needs another name, another folder or **Add a number** in one of them (see Names that write themselves).
- **Backup**: earlier versions of JustComets refuse a backup that holds custom nodes, with the settings in it (see Make a backup).

**Fixed**

- **Backup**: a file that could not be read was left out without a word, and restoring that backup then deleted it. The backup now names it and its restore leaves it alone; a restore that cannot first keep a copy of all you have changes nothing (see Make a backup).
- **Restart now** starts JustComets again when it runs from an AppImage, on Linux.
- **Observatory Control Center**: a frame for which the computer has no memory left no longer ends the program: that frame is not shown or measured, the reason is said, and the night goes on.
- **Observatory Control Center**: **Park** or a GOTO pressed just after a mount was connected and trusted again waits for its stop and then starts; before, it was refused.
- **Observation Planner**: what you type in **Exposure from motion** is no longer replaced while the window is open (see Set the exposures of a night), and a small orbit file no longer waits for the large one of the asteroids.
- **Observation Planner**: the observing report gave the moonrise 5 to 7 minutes late and the moonset as much early, and sunset, sunrise and twilight up to 2 minutes off (see The observing report).
- **Observation Planner**: rows of **Find targets** could keep old altitudes and distances to the Moon after you selected an object.
- **Image Processing**: Comet gas and dust kept the color of the average star after the Gaia services had not answered; **Cook** and **Render** now ask them again (see Gas and dust).
- **Image Processing**: **Stop** is heard while a node waits for the Gaia stars of another, and no longer counts the files of an earlier render as written.

## 2026.12.2 (beta)

Released on 2026-12-24.

**Headlines**

- **The help was rewritten**: shorter pages, numbered pictures, diagrams of every workflow and more tutorials (see Tutorials).
- **Run your telescope from JustComets (beta)**: the versions for Linux and for the Raspberry Pi 5 have the Observatory Control Center (see Observatory Control Center).
- **A package for the Raspberry Pi 5** (see Installing).
- **The rotation period of an asteroid** from its light curve, in Astrometry and Photometry, and the Observation Planner finds the asteroids worth one - with how sure their known periods are, their amplitudes and the light curves already published - and plans a whole night for one (see Rotation from the light curve).

**New**

- **Help**: rewritten for people in a hurry: every page begins with what it is for, pictures show the part they are about with numbered marks, diagrams show how things follow one another, tutorials say what you should see after each step and what to do when you do not, and the Reference has tables of the controls of each window. There are new tutorials for a first try of each module (see Tutorials).
- **Observatory Control Center (beta)**, in JustComets for Linux and the Raspberry Pi 5: takes frames, points and centers the telescope, guides, and runs whole nights from the planner's plan, through INDI. It moves real equipment and has been tried on one real rig: a window says so before the tab opens, and This is a beta says what was tried and what to do first. Its help is in every version, with a tutorial for your own rig.
- **Raspberry Pi 5**: JustComets with all its modules, as a package for Raspberry Pi OS (64-bit, Debian 13 or later), which can start with the desktop (see Installing).
- **Observatory Control Center**: six new tutorials, step by step: a first guided exposure, autofocus for the first time, a horizon mapped with a sky scan, polar alignment without the pole, a meridian flip and a first night left alone (see Tutorials).
- **Astrometry and Photometry**: the light curve of an asteroid, in the new tab **Light curve** under the viewer (a new button expands those tabs to the whole tab): measured over one night or several, it gives the rotation period and the amplitude, with the evidence and a suggested quality code, says what could still be wrong with them, keeps a study of each asteroid with one result per apparition, and writes the pictures, the line for the Minor Planet Bulletin and an ALCDEF file; in the planner, Find targets lists the asteroids for a light curve, with their known periods and how sure each is, their amplitudes, what makes one difficult, a suggested exposure and the light curve of an ALCDEF file, and a target can have a **Max time** of its own for a whole night, its block placed first when it has priority (Asteroids for a light curve) (see Rotation from the light curve, and the tutorial on three real nights).
- **Astrometry and Photometry**: the annotated image, its export and the animated GIF can show a **sky overlay** - the RA/Dec grid, the Gaia stars with their magnitudes, deep-sky objects, the other comets and asteroids of the field and the constellation - with the new part **Sky** (see The sky overlay).
- **Astrometry and Photometry**: the orbit sketch of the annotated image also shows Jupiter and Saturn on their orbits when the object is near them or beyond.
- **Astrometry and Photometry**: **Remove gradients (synthetic flat)** in Configuration, **Calibration**, takes the sky glow, the moonlight and what a flat leaves out of every frame, for a night without flats; the stars' magnitudes, measured against the sky around them, stay as they are (see Once: the configuration).
- **Astrometry and Photometry**: two more sources of Gaia stars, **ESA's Gaia archive** and **GAVO**, asked one after the other when VizieR and ARI Heidelberg both fail, or first when chosen in Configuration, **Catalog**; the light curve of an asteroid, whose comparison stars need star colors, asks an online source for its field when the reduced GRAPPA3E has none, and says so (see Configuration).
- **Astrometry and Photometry**: in frames taken long ago, an object whose orbit's epoch is more than 400 days from the image's date (a comet's more than 800) is marked with "~" in the objects table and the viewer, as its place may be off, and the status line warns when most orbits are that old.
- **Astrometry and Photometry**: **This is the target** gives a candidate found away from its predicted place its name, for the object just measured (tab Centroid fit) or for rows of the table Observations; known asteroids and stars at the place are looked for first (see This is the target).
- **Astrometry and Photometry**: a night plan (`.jcplan`) or the journal of a night in the folder of the frames is read by itself, so a candidate is recognized days later, on another computer or after it left its page (see Which candidates the list has).
- **Astrometry and Photometry**: a new tutorial for an object that is in no list.
- **Astrometry and Photometry**: frames compressed with fpack (`.fz`), as public archives such as that of the Las Cumbres Observatory give them, are read without decompressing them first, and frames whose file names hold no object can be grouped by their OBJECT card and night (Configuration, **Group frames by**; see A session, step by step).
- **Observation Planner**: a new tutorial, Observe a near-Earth candidate: the clock, the pointing and the frames of the night.
- **Observation Planner**: **Save PNG...** under the sky image of the Conjunctions window saves the picture of a conjunction with its marks as a PNG file of 3600 x 2700 pixels, its image downloaded at that size and the credit in a corner (see The sky behind a conjunction).
- **Image Processing**: **File input** reads frames compressed with fpack (`.fz`) too, from a folder with a pattern such as `*.fz`.

**Changed**

- **The license** says more about equipment: what can be damaged, that JustComets is not a safety device, and what is yours to watch (sections 7 and 8). It is now in Spanish too, and the Spanish text prevails: both are on the **About and Licensing** page and beside the program.
- **Astrometry and Photometry**: reports leave out the magnitude of an object that is saturated or has a star in its aperture, comets included, and still send its position (see What the report says of each position).
- **Astrometry and Photometry**: a stack of a candidate that Check detection did not confirm is sent only after you tick **Send the unconfirmed stacks too**; a send whose answer was lost says **Answer not known**, and the next report leaves its observations out (see Reporting a candidate).
- **Astrometry and Photometry**: a candidate no longer gives its name to a measurement near its predicted place when another known object is nearer or a star stands there; the log says so (see Candidates).
- **Astrometry and Photometry**: the blink is a bar under the viewer in place of a window, with its own choice of holding the **Stars** or the **Object** still (the stars at first, then the last choice); the viewer's **Align** sets only the stacks (see The viewer).
- **Astrometry and Photometry**: the layout of the annotated image with boxes over the image is now called **Classic** (its button in **Parts** and its name in Configuration, **Output**); nothing else changes.
- **Astrometry and Photometry**: while the objects of an image are looked for, the viewer and the target line say so and the status line shows how far the search has gone; a comet that the group names by its designation (and the OBJECT card too, when there is one) becomes the target as soon as the comets are read, without waiting seconds for the asteroids.
- **Observation Planner**: every export points at the target's place at the middle of its block; N.I.N.A., StellarMate and CCDCommander had that of its start (see Exporting the plan).
- **Observation Planner**: the block of a candidate is as long as its verdict asks for, 10 minutes at the least, in place of **Min** and **Max allocated time**, and its exposure from motion has a finer step; other objects are planned as before (see The block of a candidate).
- **Observation Planner**: in **Find targets**, a candidate that needs several fields is counted with one stack in each and the other positions only where it is found; one that trails a little, or is up only for the length of its own block, is no longer Marginal for it; and **Every** goes on reading the pages while you work in another tab, as long as one of them is the **Source** (see What your telescope can do).
- **Observation Planner**: **Add and plan in a free gap** in **Find targets** also works without a plan - the object is added with priority and **Fetch and plan** places its block first -, and when the plan has no free time for it, it asks whether to plan the whole night again with it first; **Auto exposure** needs no plan either (see Into the plan's free time).
- **Observation Planner**: in **Find targets**, the MPC's file of all asteroids is read in seconds instead of minutes; it is read down to magnitude 21 (18 before), and from **V from** on.
- **Observation Planner**: **My telescope** in **Find targets** sets the focal length, the pixel size and the image scale too, the same as in **Auto exposure**, and the camera's field follows them at once.
- **Observation Planner**: the observing report's credits give Gaia DR3's license as ESA publishes it, CC BY-NC 3.0 IGO (not for commercial use without ESA's permission), and no longer say that the report's charts and star tables may be shared under CC BY-SA 4.0.
- **Image Processing**: **Comet gas and dust** on **Automatic**, with the reduced GRAPPA3E and **Download Gaia stars** on, takes the color of sunlight from the Gaia stars, where it took the average star: an old project may look slightly different.

**Fixed**

- **Astrometry and Photometry**: a frame whose DATE-OBS holds only the date takes its hour from TIME-OBS or a card like it; without any the frame is not used, where midnight was taken before; and a time that looks like local time, or a rig's clock that was not synchronized, is warned about before a report is sent (see Notes about the time).
- **Astrometry and Photometry**: a temporary designation of 8 characters can be reported in ADES.
- **Astrometry and Photometry**: the marks of objects near the Earth in a frame, and the local ephemeris, are no longer up to a minute or two of arc off their place: the Earth's position is worked out more precisely.
- **Astrometry and Photometry**: with JPL Horizons as the ephemeris source, a session whose hours hold the target's rise, transit or set at the observer's site no longer falls back to another ephemeris.
- **Astrometry and Photometry**: the asteroid of frames taken years ago, such as an archive's, is chosen as the target: an orbit for a date years away had put a near-Earth asteroid degrees from its place.
- **Astrometry and Photometry**: a field kept from the reduced GRAPPA3E, which has no star colors, is no longer used once an online source is chosen.
- **Astrometry and Photometry**: the uncertainty ellipse of a candidate was missing for some objects whose uncertainty map the MPC does have (in a session made before, press **Refresh candidates**); so was the MPC's cloud in **Find targets**, for an object that passes near the Earth when Scout gives none.
- **Astrometry and Photometry**: the Configuration window fits a small screen: its tabs scroll, and OK and Cancel stay in reach.
- **Observation Planner**: **Fetch and plan** that fails, is cancelled or misses an object that has a block leaves the plan you had.
- **Observation Planner**: with the reduced GRAPPA3E, which has no star colors, the observing report gave Gaia's G magnitudes as V: it now asks the online services for the colors, and without them it says so and lists no comparison stars (see The observing report).
- **Observation Planner**: in **Find targets**, the uncertainty ellipse of an object is no longer read from the wrong columns at a half hour in which it rises, transits or sets.
- **Observation Planner**: the MPC's file of all asteroids (300 MB) also arrives over a slow line - the download has 6 hours instead of 20 minutes -, and one that failed is not begun again by itself for a day.
- **Image Processing**: **Color calibration** (Photometric) could not work with the reduced GRAPPA3E, which has no star colors: with **Download Gaia stars** on it now gets them online, and otherwise it says what is missing.

## 2026.12.1 (beta)

Released on 2026-12-15.

**Headlines**

- **A backup of every setting**: one file with the settings and presets of every module, to bring back after a broken disk or on another computer.
- **Finding targets has moved** in the Observation Planner: the new first tab, **Find targets**, takes the place of the web import of the frame **Targets and web import**, with the same lists and what each object does over your site tonight (see Where the import went).
- **Near-Earth objects** in the Observation Planner: **Find targets** also lists the candidates of the MPC's confirmation pages, close approaches and JPL's impact risk list, says which of them your telescope can do tonight and adds them to your plan.
- **Candidates of the confirmation pages** in Astrometry and Photometry: found in your frames with the area where each may be, stacked on their motion, measured as trails when they are fast and checked in three separate stacks when they are faint.
- **Reports of candidates to the MPC** in Astrometry and Photometry: in the batches it asks for, also for a NEO candidate of your own, with the MPC's answer beside each observation.
- **A second layout of the annotated image** in Astrometry and Photometry, **JustComets**: the image left free and the data in a panel beside it, with a dial of directions, a coma profile and an orbit sketch.
- **Text layout** in Image Annotation: each set of texts in the corner you choose, in a band under the picture, above it or laid over it.

**New**

- **Settings**: **Save backup...** keeps every setting of JustComets in one file and **Restore backup...** brings them back, also on another computer (without its window places and the folders that are not on this one); JustComets also keeps automatic backups before a restore and at a new version (see Backup).
- **Observation Planner**: the comets and asteroids of **Find targets** - Aerith's weekly comets, COBS's, the MPC's newest comets and its files of orbits - are shown with whether and for how long your site can observe them in the planned night, their best altitude and its time, the Moon, the elongation, the distances and the perihelion, worked out on your computer, and with the altitude curve of the one you select; filters by name, magnitude, altitude and **Observable tonight**; the last list of each source is kept for use offline (see Finding targets).
- **Observation Planner**: **Find targets** reads the Minor Planet Center's confirmation pages (NEOCP and PCCP) on demand, shows each object's score, magnitude, observations, arc and how long it has not been seen, with the scores, impact rating and position uncertainty of NASA/JPL's Scout beside them and, from each object's ephemeris, its motion and what your site sees tonight (altitude now and best, the hours it can be observed, the distance to the Moon) and a verdict for your telescope - feasible with the minutes it costs (your camera's readout and every field its uncertainty needs counted), marginal or not feasible, with its reason -, draws where the selected object may be (its uncertainty cloud beside your camera's field, over the next 12 hours, and on the sky chart for planned objects), filters them, and adds the ones you select to the list of targets; the last list is kept and shown offline with its age (see Finding targets).
- **Observation Planner**: a target's exposure can follow its motion - **auto** in its **Exposure (s)** cell, switched from the table's right-click menu and on by itself for the objects added from **Find targets** -: it is worked out again each time the night is planned, from the fastest motion while the target can be observed, until you type a value (see An exposure that follows the motion).
- **Observation Planner**: a block warns, in its row, the graph, the plan text and the export windows, when its object crosses more than half the camera's field during the block or when one field does not hold the uncertainty Find targets fetched, once you have given your camera's sensor in **My telescope**; nothing in the plan changes (see Warnings of a block).
- **Observation Planner**: the export windows of a plan with candidates of the confirmation pages say how old their positions are, the ASCII table, the observing report and the night plan carry the MPC's rule on their data, and the night plan keeps each position's motion, direction and uncertainty (see Candidates of the confirmation pages).
- **Observation Planner**: **Add and plan in a free gap** in **Find targets** plans an object that turns up during the night into the plan's free time, without moving any other block (see Into the plan's free time).
- **Observation Planner**: **Changes** in **Find targets** lists what changed on the confirmation pages since noon at your site - new objects, new observations, objects that left a page and what became of them -, moves a target that got a designation to its new name by a button, marks a planned candidate whose newer ephemeris moved it or that left a page (**Update plan** takes the newer ephemeris, the blocks keeping their times), and can play a sound for a new feasible object (see The night's changes).
- **Observation Planner**: **Find targets** has three sources of designated near-Earth objects, to evaluate and add as the pages' objects: from NASA/JPL, **Close approaches**, the objects that pass the Earth within the distance and the days you choose, with the moment, distance and speed of each approach, and the **Impact risk list** of Sentry, with each object's impact probability, Palermo and Torino scales and last observation; from the Minor Planet Center, the **NEOs needing observations**, those with a poorly known orbit by the date they were last observed, with their oppositions or arc and uncertainty; the selected object's 3-sigma ellipse from JPL Horizons is drawn beside your camera's field as the pages' clouds are (see Close approaches, The impact risk list and NEOs needing observations).
- **Observation Planner**: a button beside the **Presets** list puts the selected preset's saved values back after you changed them.
- **Astrometry and Photometry**: when the object of a group is not chosen as the target by itself, the viewer and the log say why (not plate solved, not in the orbit files, outside the image, too faint...).
- **Astrometry and Photometry**: **Send to MPC** asks the **Unusual object?** of the MPC's own form before the send and sends it with the report: choose **New Comet** for a possible new comet, one object at a time (see Sending to the MPC).
- **Astrometry and Photometry**: **Activity** prepares a report of cometary activity (coma, tail) of an object that is not a known comet for the MPC: you copy it into the MPC's form, or **Send to MPC...** sends it after you confirm what will be sent (see Reporting cometary activity).
- **Astrometry and Photometry**: the annotated image has a second layout, **JustComets**, chosen with **JC** in **Parts**: the image keeps only the marks on the target, a dial with the directions of the Sun and away from it, the measured tail, -v and the motion, a scale bar with its length in kilometres at the object and the enlarged view; the data are in a panel added at its right or its left - the full name, the position, the measurement with the coma and the tail in kilometres, the geometry with the perihelion, how the image was made, the equipment and the observer - with a coma profile, an orbit sketch and the program's name. Each part has its switch in **Parts**, and the panel's background color, size and side are set in Configuration, **Output** (see The annotated image and its parts).
- **Astrometry and Photometry**: **Measure coma and tail** measures the diameter of the coma and the length and position angle of the tail on the image of an observation - the program suggests them, you drag a circle and a line - and writes them in the annotated image, the Observations table, the CSV table and the activity report (see The coma and the tail).
- **Astrometry and Photometry**: the candidates of the MPC's NEO Confirmation Page are found in the frames beside the possible comets (from the lists the program kept of that night, when it has them), with a magnitude limit of their own (V 21 at first) and downloaded by **Refresh candidates**; a candidate the MPC has named since is shown with its new designation, which its observations not yet sent take; **Refresh candidates** draws the uncertainty clouds of the candidates in the frames, and on a stack aligned on a candidate a Ctrl+click in its cloud stacks the frames again along the nearest variant orbit (see Candidates of the confirmation pages).
- **Astrometry and Photometry**: **Check detection** stacks the frames of a stack aligned on the target again in three sets and shows in how many the object is found, or that it moves too little to tell; **Accept** keeps the verdict in the new **Detection** column of the Observations table (see Check detection).
- **Astrometry and Photometry**: a target that moves more than half the stars' width in one exposure can be measured as a trail - a line of its motion fitted for its middle - with the new **Trail** box beside **Accept**, ticked by itself for a candidate of the NEO page, a known near-Earth object, a new object of your own or a trail longer than two star widths, never for a comet, and its magnitude in an aperture of the trail's shape (see A target that trails).
- **Astrometry and Photometry**: the new **Timing** column of the Observations table gives how far the target moves in the time of **Clock accuracy**, in orange when that is larger than the uncertainty of the position itself, and a session whose frame times are all whole seconds says so when it is opened (see Checking the camera's clock).
- **Astrometry and Photometry**: a report with candidates of the confirmation pages or new objects of your own is sent to the MPC in batches, each with the kind of object and, where the MPC asks for one, the key word, and its own **Confirm send**, and saved as a file for each; **Report quality** checks their positions in each night, what **Check detection** said of their stacks and their O-C along and across the motion (see Batches).
- **Astrometry and Photometry**: a new object of your own can be marked as a **NEO candidate**, with the button beside **Activity**, and sent to the MPC as one (see A NEO candidate of your own).
- **Astrometry and Photometry**: after a send to the MPC's production service the program asks once, five minutes later, whether the report was accepted and what became of each observation - the new column **MPC** -, and again with **MPC's answer**, whose menu also helps to withdraw a candidate or to say that it is artificial or a comet (see The MPC's answer). Untick **Ask the MPC for its answer 5 minutes after a send** in Configuration, **Observer**, to leave the automatic question out.
- **Astrometry and Photometry**: **Report quality** plots your O-C of a candidate of the confirmation pages along and across its motion and, with **Other stations**, those of the other observers beside them, which can show an error of your clock (see The other stations of a candidate).
- **Documentation**: new tutorials follow a near-Earth candidate through a night: measuring it and reporting it, after finding and planning it.
- **Image Annotation**: the texts come in sets - object, exposures, equipment, credit, astrometry, observing geometry, notes - each written in the corner you choose, in the order and size you choose; a band above the picture, and bands laid over the picture at an opacity; a credit line of your own; the astrometry written readably (date, RA, Dec, magnitude, code); the picture mirrored horizontally or vertically (see The bands and their texts).

**Changed**

- Near-Earth asteroids are shown in rust red in the object lists, no longer in blue, once the program knows them to be near-Earth objects (from an ephemeris of Horizons, the MPC's orbit files, JPL's close approaches and risk list); the tooltip names the class, Atira, Aten, Apollo or Amor (see The colors of the object lists).
- **Observation Planner**: choosing targets from a list is now done in the tab **Find targets**, the first one and the one the planner opens with; **Import source**, its filters and **Import / preview** are gone from the frame at the top left, now **Targets**, where you type targets and clear them as before. The tab starts with the import source and the magnitudes you used last. Adding objects keeps the plan you have instead of clearing it, **Filter by latitude** is replaced by **Observable tonight**, and **Fetch and plan** pressed in the tab shows the schedule when it is ready. Sessions and presets saved before still open; the import's settings in a session are no longer used (see Where the import went).
- **Observation Planner**: the night plan file (`.jcplan`) is now version 2: an earlier JustComets refuses it, so bring the program that runs the night up to date first; plans saved before still open.
- **Observation Planner**: when the Minor Planet Center or NASA/JPL answers that it is busy or gets too many requests, **Fetch and plan** and **Find targets** do not ask it again for a quarter of an hour, or as long as its answer asks, and say until when, instead of asking again at once.
- **Observation Planner**: **Update** in **Presets** asks before it replaces the selected preset.
- **Observation Planner**: an object of the Minor Planet Center's confirmation pages is looked up at its confirmation service whatever the Ephemeris provider - with NASA/JPL Horizons chosen such a target failed before - and at NASA/JPL's Scout when that service has no answer; the target table marks its ephemeris as old after 30 minutes (see Where the ephemerides come from).
- **Astrometry and Photometry**: the annotated image, also as **Image** and **GIF** export it, has more on it: the comet's name, the motion and the measured tail in the compass, a legend of its lines, a scale bar with its length in kilometres at the object, the signal to noise and FWHM, and the days from the perihelion and q. An orbit sketch and a coma profile can be added. Each has its button in **Parts**, except the name, which goes with **Object** (see The annotated image and its parts). **Annotated photo zoom** starts at 1x in place of 2x; an installation that saved its Configuration keeps its value.
- **Astrometry and Photometry**: the known objects of a frame are now placed as seen from your site (its observatory code, or **Own site...**) instead of from the center of the Earth, and the near-Earth asteroids come from the MPC's `NEA.txt`: their places in the Objects list and in the viewer move by a few arcseconds, an object passing close to the Earth by much more (see Measuring a target).
- **Image Annotation**: the options are grouped in frames, and the exposures are a line of their own with their total (`30x60" exposures, 30 min in all`) instead of the end of the equipment's second line; a session saved before opens with that line (with a fixed band height, the band may need to be taller). A preset saved now also keeps the credit, the mirrors and the whole look of the bands, and choosing it sets them; one saved before still sets only the equipment lines and the rotation.
- **Astrometry and Photometry**: a stack and its own frames are now reported together, with a warning, instead of blocking the MPC reports and **Send to MPC**; tick **Exclude** on one or the other to leave it out.
- **Astrometry and Photometry**: the ADES report gives the uncertainty of the time (`rmsTime`) of objects fast enough for the clock to matter - their `rmsRA` and `rmsDec` are then those of the measurement alone, smaller than before -, and a single position of a candidate or of a new object of your own in a night can no longer be sent: the MPC refuses the whole message for it (for an object with a designation the send window gives a note).
- **Astrometry and Photometry**: an observation takes the designation of a candidate of the confirmation pages only when the candidate is the target; one measured beside its predicted place stays unidentified, and the log says so (see Candidates of the confirmation pages).
- **Astrometry and Photometry**: **Include already sent (resend)** leaves out the observations that the MPC has by its answer, unless you changed them; and new observations of an object of your own of which another night was sent before need another temporary designation, as the MPC asks (see The MPC's answer).
- **Astrometry and Photometry**: with a color camera the FoCAs boxes and Afrho are now measured in the red channel, the nearest to the R band and the one with the least of a comet's gas, instead of the average of the channels: a comet with much gas comes out fainter (a magnitude and more in the large boxes), a dusty one almost the same. **Color camera channel** of the group **FoCAs** in the Configuration sets another channel, or the average as before; the FoCAs report measures the accepted observations again by itself (see Photometry and FoCAs).
- **Astrometry and Photometry**: the field stars inside the FoCAs boxes are now taken out - their light, or their trails in a stack aligned on the comet, is replaced by the coma at the same distance from the comet -, so a comet in a crowded field no longer comes out too bright in the large boxes; the result says how many stars and how much of a box. **Take the field stars out of the boxes** of the group **FoCAs** in the Configuration switches it off; the FoCAs report measures the accepted observations again by itself.

**Fixed**

- The license agreement - in the setup, beside the program and on **About and Licensing** - names the version and the month of the build, no longer "Version 1.0, November 2026".
- **Observation Planner**: the **Status / reason** column no longer cuts its text when the table is wider than its view.
- **Astrometry and Photometry**: wrong plate solutions in crowded fields, which put the target's predicted place in the wrong spot: a solution is now kept only when it is beyond doubt, and a frame whose header gives a place a degree or two from the field is still solved (a session processed before keeps its solutions until **Reprocess**).
- **Astrometry and Photometry**: frames named like `C-2024-J3` are now known as the comet C/2024 J3, and its target is chosen by itself.
- **Astrometry and Photometry**: some comet observations were left out of the FoCAs report ("comet distances unknown"), and a comet picked before the objects of the image were known was measured as a star - and, when accepted at once, kept as a plain object without its FoCAs photometry: **Accept** now waits a moment for the comets of the image and for the magnitude, and such observations of a session are marked as comets when it is opened, so that the FoCAs report has them (an 80-column report then writes their magnitudes as total, `T`). Observations accepted before keep their magnitudes.
- **Astrometry and Photometry**: the FoCAs magnitudes and Afrho came out too bright - by more than a magnitude for distant comets and for long stacks aligned on the comet -, and a target's magnitude from a stack aligned on it was too bright as well: the comparison stars are now measured where they are not trailed, and for FoCAs with all their light. The column **FC** of the report is now the brightness of the sky background. The FoCAs report measures a session's accepted observations again by itself - the status line shows its progress, and **Cancel** there stops it -; their magnitudes in the MPC reports stay as they were accepted (see Photometry and FoCAs).
- **Astrometry and Photometry**: a possible comet of the PCCP chosen as the target by itself, when it was not among the objects found in the frame, was measured as an asteroid; it is now measured as a comet, as when it is chosen in the list.
- **Astrometry and Photometry**: **Refresh candidates** no longer drops a saved candidate of the session when the Minor Planet Center does not answer for it.
- **Astrometry and Photometry**: the compass of the annotated image starts at the middle of its box, so that its letters and lines are no longer cut, however the frame is turned; and **GIF** first asks for the directions and distances of the observations whose image was never opened, whose frames came out without them.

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
