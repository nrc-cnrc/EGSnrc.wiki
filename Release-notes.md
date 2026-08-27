## Releases

- [EGSnrc 2026](#egsnrc-2026)
- [EGSnrc 2025](#egsnrc-2025)
- [EGSnrc 2023](#egsnrc-2023)
- [EGSnrc 2021](#egsnrc-2021)
- [EGSnrc 2020](#egsnrc-2020)
- [EGSnrc 2019](#egsnrc-2019)
- [EGSnrc 2018](#egsnrc-2018)
- [EGSnrc 2017](#egsnrc-2017)
- [EGSnrc 2016](#egsnrc-2016)

## EGSnrc 2026

Listed below are the most notable changes introduced in [EGSnrc
2026](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2026), released on 26
August 2026. You can also review the list of [all pull requests](#all-changes) merged for this release. More fine-grained information about modifications is provided by the [commit
history](https://github.com/nrc-cnrc/EGSnrc/commits/v2026) (`git log v2025..v2026`) and the list of [all file modifications](https://github.com/nrc-cnrc/EGSnrc/compare/v2025..v2026) since the previous release (`git log --patch v2025..v2026`).

### Executive summary
This release includes some pretty big new features! In particular:

- Materials can now be fully defined inside the input file and will use the same algorithm that the ESTAR website used for density corrections. No more messing around with .pegs4dat or .density files (but you can if you want)!
- Check out the new **Editor** tab in `egs_view`. This tab lets you edit your .egsinp files with autocompletion support and syntax highlighting. It's brand new, so please report any bugs or requests!
- Tetrahedral mesh files were already supported, but now there's direct STL (triangular) mesh support. One surface & material per file.
- In terms of terminology, it's worth noting that we've removed usage of *restart* when talking about phase-space files, because it was confusing when combined with talk of restarting a simulation. So now we *rewind* a phase-space and *resume* a simulation.

### Most notable changes
| egs++ new features
|:------------------------------------------------------------
Integrate ESTAR density effect corrections into EGSnrc by @rtownson in [#888](https://github.com/nrc-cnrc/EGSnrc/pull/888)
Add triangular mesh support and octree acceleration by @a-l-demelo in [#1057](https://github.com/nrc-cnrc/EGSnrc/pull/1057)
Add egs_view egsinp editor with autocompletion, and Qt6 support by @Xuan-Zheng05 in [#1164](https://github.com/nrc-cnrc/EGSnrc/pull/1164)
A novel particle source egs_focal_spot_source for egs++ by @Apelova in [#1251](https://github.com/nrc-cnrc/EGSnrc/pull/1251)
Add mesh support to egs_dose_scoring by @rtownson in [#1276](https://github.com/nrc-cnrc/EGSnrc/pull/1276)
Remove the need for a ramp when using egsphant files by @rtownson in [#1336](https://github.com/nrc-cnrc/EGSnrc/pull/1336)

| egs++ bug fixes
|:------------------------------------------------------------
Fix #1312: egs_phd bug for radionuclide and phsp by @rtownson in [#1314](https://github.com/nrc-cnrc/EGSnrc/pull/1314)
Fix dynamic geometry critical bug in some apps by @rtownson in [#1401](https://github.com/nrc-cnrc/EGSnrc/pull/1401)

| EGSnrc core
|:------------------------------------------------------------
Remove ambiguous terminology with "restart" across EGSnrc by @ftessier in [#1215](https://github.com/nrc-cnrc/EGSnrc/pull/1215)
Fix #1422: Electric field work not applied to energy of charged particles by @rtownson in [#1430](https://github.com/nrc-cnrc/EGSnrc/pull/1430)

| Mortran codes
|:------------------------------------------------------------
Fix #1253: RZ codes IAEA phase-space particle charge not used by @rtownson in [#1256](https://github.com/nrc-cnrc/EGSnrc/pull/1256)

### All merged pull requests

(chronological order, full changelog: https://github.com/nrc-cnrc/EGSnrc/compare/v2025...v2026)

* Fix #1253: RZ codes IAEA phase-space particle charge not used by @rtownson in [#1256](https://github.com/nrc-cnrc/EGSnrc/pull/1256)
* Refine issue templates for clarity and consistency by @ftessier in [#1199](https://github.com/nrc-cnrc/EGSnrc/pull/1199)
* Fix edknrc $MXREG to match $MAXCDOSE and $MAXRADII by @rtownson in [#1217](https://github.com/nrc-cnrc/EGSnrc/pull/1217)
* Fix fluence rectangle transform bug by @blakewalters in [#1259](https://github.com/nrc-cnrc/EGSnrc/pull/1259)
* Add a check in egs_isotropic_source that max_phi > min_phi by @rtownson in [#1329](https://github.com/nrc-cnrc/EGSnrc/pull/1329)
* Fix gcc14 compiler support by @rtownson in [#1342](https://github.com/nrc-cnrc/EGSnrc/pull/1342)
* Remove ambiguous terminology with "restart" across EGSnrc by @ftessier in [#1215](https://github.com/nrc-cnrc/EGSnrc/pull/1215)
* Fix g calc type 1 bug by @mainegra in [#1228](https://github.com/nrc-cnrc/EGSnrc/pull/1228)
* Fix phsp scoring outside the geometry on entry by @rtownson in [#1273](https://github.com/nrc-cnrc/EGSnrc/pull/1273)
* Fix #1312: egs_phd bug for radionuclide and phsp by @rtownson in [#1314](https://github.com/nrc-cnrc/EGSnrc/pull/1314)
* Fix #1340: qt5 egs_view compiler error for QMainWindow by @rtownson in [#1341](https://github.com/nrc-cnrc/EGSnrc/pull/1341)
* Fix egs_cbct combining crashed runs by @rtownson in [#1363](https://github.com/nrc-cnrc/EGSnrc/pull/1363)
* Zero energy deposited by track ends in vacuum by @blakewalters in [#1144](https://github.com/nrc-cnrc/EGSnrc/pull/1144)
* Fix #512: pegsless error reading media consisting of a single element by @blakewalters in [#1182](https://github.com/nrc-cnrc/EGSnrc/pull/1182)
* Change configure.expect script to overwrite existing .conf by @rtownson in [#1222](https://github.com/nrc-cnrc/EGSnrc/pull/1222)
* Add ensdf parsing to ignore NN neutron record by @rtownson in [#1243](https://github.com/nrc-cnrc/EGSnrc/pull/1243)
* Bug fix and minor fluence calculations issues by @mainegra in [#1267](https://github.com/nrc-cnrc/EGSnrc/pull/1267)
* Fix Th-234 LNHB ensdf parsing bug by @rtownson in [#1270](https://github.com/nrc-cnrc/EGSnrc/pull/1270)
* Fix #1300: egs_view segmentation fault with dynamic geometries by @rtownson in [#1307](https://github.com/nrc-cnrc/EGSnrc/pull/1307)
* Fix bug in egs_circle_perpendicular by @rtownson in [#1380](https://github.com/nrc-cnrc/EGSnrc/pull/1380)
* Add getLastTime to egs_radionuclide_source by @rtownson in [#1381](https://github.com/nrc-cnrc/EGSnrc/pull/1381)
* Integrate ESTAR density effect corrections into EGSnrc by @rtownson in [#888](https://github.com/nrc-cnrc/EGSnrc/pull/888)
* Add triangular mesh support and octree acceleration by @a-l-demelo in [#1057](https://github.com/nrc-cnrc/EGSnrc/pull/1057)
* Improve label parsing and add labels to egs_kerma by @rtownson in [#1343](https://github.com/nrc-cnrc/EGSnrc/pull/1343)
* A novel particle source egs_focal_spot_source for egs++ by @Apelova in [#1251](https://github.com/nrc-cnrc/EGSnrc/pull/1251)
* Add egs_view egsinp editor with autocompletion, and Qt6 support by @Xuan-Zheng05 in [#1164](https://github.com/nrc-cnrc/EGSnrc/pull/1164)
* Update egs-parallel PBS submission scripts by @rtownson in [#1234](https://github.com/nrc-cnrc/EGSnrc/pull/1234)
* Add mesh support to egs_dose_scoring by @rtownson in [#1276](https://github.com/nrc-cnrc/EGSnrc/pull/1276)
* Small stuff - standing PR for typo fixes by @rtownson in [#1323](https://github.com/nrc-cnrc/EGSnrc/pull/1323)
* Remove the need for a ramp when using egsphant files by @rtownson in [#1336](https://github.com/nrc-cnrc/EGSnrc/pull/1336)
* Add missing include in egs_focal_spot_source by @rtownson in [#1387](https://github.com/nrc-cnrc/EGSnrc/pull/1387)
* Add 'fwhm' input key to angular spread source by @cptfinch in [#1384](https://github.com/nrc-cnrc/EGSnrc/pull/1384)
* Fix radionuclide beta spectrum output directory by @rtownson in [#1398](https://github.com/nrc-cnrc/EGSnrc/pull/1398)
* Fix dynamic geometry critical bug in some apps by @rtownson in [#1401](https://github.com/nrc-cnrc/EGSnrc/pull/1401)
* Fix compiler error in egs_ng_geometry by @rtownson in [#1407](https://github.com/nrc-cnrc/EGSnrc/pull/1407)
* Fix infinite loop in egs_isotropic_source by @MattInglisWhalen in [#1418](https://github.com/nrc-cnrc/EGSnrc/pull/1418)
* Fix #1422: Electric field work not applied to energy of charged particles by @rtownson in [#1430](https://github.com/nrc-cnrc/EGSnrc/pull/1430)
* Overhaul the estar code design by @rtownson in [#1396](https://github.com/nrc-cnrc/EGSnrc/pull/1396)
* Improve egs_editor performance, fix egs_editor library names bug by @rtownson in [#1443](https://github.com/nrc-cnrc/EGSnrc/pull/1443)
* Fix egs_configure and windows compilation with estar by @rtownson in [#1445](https://github.com/nrc-cnrc/EGSnrc/pull/1445)

## EGSnrc 2025

Listed below are the most notable changes introduced in [EGSnrc
2025](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2025), released on 14
January 2025 (there was no release in 2024). You can also review the list of [all pull requests](#all-changes) merged for this release. More fine-grained information about modifications is provided by the [commit
history](https://github.com/nrc-cnrc/EGSnrc/commits/v2025) (`git log v2023..v2025`) and the list of [all file modifications](https://github.com/nrc-cnrc/EGSnrc/compare/v2023..v2025) since the previous release (`git log --patch v2023..v2025`).

### Most notable changes

| egs++ new features
|:------------------------------------------------------------
Add isotropic source filtering by medium by @rtownson in [#1219](https://github.com/nrc-cnrc/EGSnrc/pull/1219)
Add dynamic geometries and dynamic shapes by @rtownson in [#1197](https://github.com/nrc-cnrc/EGSnrc/pull/1197)
Add the egs_gammaspec app by @rtownson in [#910](https://github.com/nrc-cnrc/EGSnrc/pull/910)

| egs++ bug fixes
|:------------------------------------------------------------
Several improvements and bug fixes for egs kerma by @mainegra in [#1196](https://github.com/nrc-cnrc/EGSnrc/pull/1196), [#1236](https://github.com/nrc-cnrc/EGSnrc/pull/1236)
egs_fluence_scoring: Fix several bugs by @mainegra in [#1105](https://github.com/nrc-cnrc/EGSnrc/pull/1105)
Fix egs++ iaea phsp scoring electron energy by @rtownson in [#1077](https://github.com/nrc-cnrc/EGSnrc/pull/1077)
Fix #1065: Source collection fluence by @blakewalters in [#1076](https://github.com/nrc-cnrc/EGSnrc/pull/1076)

### All merged pull requests

(chronological order, **full changelog:** https://github.com/nrc-cnrc/EGSnrc/compare/v2023...v2025)

* Fix egs kerma diff flu output for log-scale bug by @mainegra in [#1236](https://github.com/nrc-cnrc/EGSnrc/pull/1236)
* Fix dynamic track compilation on old compilers by @rtownson in [#1232](https://github.com/nrc-cnrc/EGSnrc/pull/1232)
* Fix doxygen compilation for dynamic geometry documentation by @rtownson in [#1226](https://github.com/nrc-cnrc/EGSnrc/pull/1226)
* Fix track sorting for dynamic ptracks on Windows by @rtownson in [#1224](https://github.com/nrc-cnrc/EGSnrc/pull/1224)
* Fix fluence label compiler error caused by PR [#1170](https://github.com/nrc-cnrc/EGSnrc/pull/1170) by @rtownson in [#1221](https://github.com/nrc-cnrc/EGSnrc/pull/1221)
* Add isotropic source filtering by medium by @rtownson in [#1219](https://github.com/nrc-cnrc/EGSnrc/pull/1219)
* Add tutor4pp application to EGSnrc to enable course lab by @ftessier in [#1206](https://github.com/nrc-cnrc/EGSnrc/pull/1206)
* Add dynamic geometries and dynamic shapes by @rtownson in [#1197](https://github.com/nrc-cnrc/EGSnrc/pull/1197)
* Several improvements and bug fixes for egs kerma by @mainegra in [#1196](https://github.com/nrc-cnrc/EGSnrc/pull/1196)
* Fix bug in UBS/BCSE EII photon splitting block in BEAMnrc by @mainegra in [#1194](https://github.com/nrc-cnrc/EGSnrc/pull/1194)
* Fix #1192: Compiler error when MXSTACK increased by @rtownson in [#1193](https://github.com/nrc-cnrc/EGSnrc/pull/1193)
* Fix (dyn/sync)jaw definition using field dimensions by @blakewalters in [#1177](https://github.com/nrc-cnrc/EGSnrc/pull/1177)
* Fix #768: Documentation for BEAM_SIZE by @blakewalters in [#1175](https://github.com/nrc-cnrc/EGSnrc/pull/1175)
* Fix #821: Load i_phsp_out when reading dosxyznrc .egsinp file by @blakewalters in [#1171](https://github.com/nrc-cnrc/EGSnrc/pull/1171)
* Fix #1004: Beamdp axis labels are confusing by @blakewalters in [#1170](https://github.com/nrc-cnrc/EGSnrc/pull/1170)
* Update the astyle options file to be compatible with newer versions of astyle by @rtownson in [#1163](https://github.com/nrc-cnrc/EGSnrc/pull/1163)
* Check for endianness definitions in IAEA utilities by @mchamberland in [#1152](https://github.com/nrc-cnrc/EGSnrc/pull/1152)
* Fix #1131: Clarify comment about ms conditional by @ftessier in [#1132](https://github.com/nrc-cnrc/EGSnrc/pull/1132)
* Fix #1129: Update edk template doc to match manual by @ftessier in [#1130](https://github.com/nrc-cnrc/EGSnrc/pull/1130)
* Fix parallel phsp source partition by @blakewalters in [#1126](https://github.com/nrc-cnrc/EGSnrc/pull/1126)
* egs_fluence_scoring: Fix several bugs by @mainegra in [#1105](https://github.com/nrc-cnrc/EGSnrc/pull/1105)
* Configuration and documentation for building and running in Codespaces or Development Container by @markphip in [#1101](https://github.com/nrc-cnrc/EGSnrc/pull/1101)
* Add support for Linux aarch64 architecture (ARM) by @markphip in [#1100](https://github.com/nrc-cnrc/EGSnrc/pull/1100)
* Fix a c++14 mingw compiler error and some warnings by @rtownson in [#1082](https://github.com/nrc-cnrc/EGSnrc/pull/1082)
* Fix egs++ iaea phsp scoring electron energy by @rtownson in [#1077](https://github.com/nrc-cnrc/EGSnrc/pull/1077)
* Fix #1065: Source collection fluence by @blakewalters in [#1076](https://github.com/nrc-cnrc/EGSnrc/pull/1076)
* Fix egs_circle_perpendicular critical bug by @rtownson in [#1072](https://github.com/nrc-cnrc/EGSnrc/pull/1072)
* Fix egs_xyzrepeater bug by @mainegra in [#1069](https://github.com/nrc-cnrc/EGSnrc/pull/1069)
* Fix #1031: Added pegsless source files to edknrc.make by @blakewalters in [#1055](https://github.com/nrc-cnrc/EGSnrc/pull/1055)
* Fix errors in flurznrc_template.egsinp by @blakewalters in [#1054](https://github.com/nrc-cnrc/EGSnrc/pull/1054)
* Fix #1018: Number of brems events miscounted for DBS in BEAMnrc by @rtownson in [#1019](https://github.com/nrc-cnrc/EGSnrc/pull/1019)
* Fix radiative splitting ao by @mainegra in [#1011](https://github.com/nrc-cnrc/EGSnrc/pull/1011)
* Increase $MXBRSPLIT to 5000 by @blakewalters in [#1005](https://github.com/nrc-cnrc/EGSnrc/pull/1005)
* Add missing EGSnrc contributor names since 2015 by @ftessier in [#966](https://github.com/nrc-cnrc/EGSnrc/pull/966)
* Fix #959: Update transport parameters documentation by @ftessier in [#960](https://github.com/nrc-cnrc/EGSnrc/pull/960)
* Add the egs_gammaspec app by @rtownson in [#910](https://github.com/nrc-cnrc/EGSnrc/pull/910)

## EGSnrc 2023

Listed below are the most notable changes introduced in [EGSnrc
2023](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2023), released on 15
February 2023 (there was no release in 2022). You can also review the list of [all pull requests](#all-changes) merged for this release. More fine-grained information about modifications is provided by the [commit
history](https://github.com/nrc-cnrc/EGSnrc/commits/v2023) (`git log v2021..v2023`) and the list of [all file modifications](https://github.com/nrc-cnrc/EGSnrc/compare/v2021..v2023) since the previous release (`git log --patch v2021..v2023`).

### Most notable changes

| EGSnrc core
|:------------------------------------------------------------
| [#958](https://github.com/nrc-cnrc/EGSnrc/pull/958) Fix photonuclear cross section biasing when using cross section enhancement
[#845](https://github.com/nrc-cnrc/EGSnrc/pull/845) Fix serious bug in MCDF-XCOM photoelectric routine
[#705](https://github.com/nrc-cnrc/EGSnrc/pull/705) Fix wrong I-value for aluminum alloys

| egs++
|:------------------------------------------------------------
[#896](https://github.com/nrc-cnrc/EGSnrc/pull/896) Use position/direction from base source for the radionuclide source
[#887](https://github.com/nrc-cnrc/EGSnrc/pull/887) Implement EGS_Mesh geometry for simulation inside CAD models
[#836](https://github.com/nrc-cnrc/EGSnrc/pull/836) Add generic fluence scoring ausgab object (AO)
[#759](https://github.com/nrc-cnrc/EGSnrc/pull/759) Fix egs++ 3ddose output and change getMass to getVolume

| BEAMnrc and DOSXYZnrc
|:------------------------------------------------------------
[#906](https://github.com/nrc-cnrc/EGSnrc/pull/906) Add 3ddose_tools as a third-party submodule
[#895](https://github.com/nrc-cnrc/EGSnrc/pull/895) Fix revert egsphant to egs_brachy encoding
[#878](https://github.com/nrc-cnrc/EGSnrc/pull/878) Fix BEAMnrc synchdmlc component module bugs

### New contributors

* [**@mpayrits**](https://github.com/mpayrits) made their first contribution in [#717](https://github.com/nrc-cnrc/EGSnrc/pull/717)
* [**@MartinMartinov**](https://github.com/MartinMartinov) made their first contribution in [#759](https://github.com/nrc-cnrc/EGSnrc/pull/759)

### All changes

(chronological order, **full changelog:** https://github.com/nrc-cnrc/EGSnrc/compare/v2021...v2023)

* Fix g bug: SEGFAULT when using spectrum by @mainegra in [#714](https://github.com/nrc-cnrc/EGSnrc/pull/714)
* Fix buffer overflow from scoring bin rounding by @mxxo in [#864](https://github.com/nrc-cnrc/EGSnrc/pull/864)
* Check that ir is not -1 for region dose scoring by @mxxo in [#829](https://github.com/nrc-cnrc/EGSnrc/pull/829)
* Document NRC brems cross section option by @mxxo in [#877](https://github.com/nrc-cnrc/EGSnrc/pull/877)
* Fix buffer overflow from scoring vacuum media dose by @mxxo in [#861](https://github.com/nrc-cnrc/EGSnrc/pull/861)
* Fix serious bug in MCDF-XCOM PE routine by @mainegra in [#845](https://github.com/nrc-cnrc/EGSnrc/pull/845)
* Increase the list of colours for the BEAMnrc gui by @rtownson in [#713](https://github.com/nrc-cnrc/EGSnrc/pull/713)
* Add git hash, branch and compile time to egs++ output by @rtownson in [#414](https://github.com/nrc-cnrc/EGSnrc/pull/414)
* Fix #573: wrong I-value for aluminum alloys by @ftessier in [#705](https://github.com/nrc-cnrc/EGSnrc/pull/705)
* Guard against more than one track_scoring object in egsinp by @mxxo in [#751](https://github.com/nrc-cnrc/EGSnrc/pull/751)
* Fix out-of-bounds read in `egs_view` by making region arrays the same size by @mxxo in [#756](https://github.com/nrc-cnrc/EGSnrc/pull/756)
* Fix a mistake in the getting-started solutions by @rtownson in [#787](https://github.com/nrc-cnrc/EGSnrc/pull/787)
* Document egs++ rng definition block by @mxxo in [#794](https://github.com/nrc-cnrc/EGSnrc/pull/794)
* Fix #803 a quiksyncdef error from DYNJAWS in BEAMnrc GUI by @rtownson in [#806](https://github.com/nrc-cnrc/EGSnrc/pull/806)
* Increase $MIN_GAP from 0.01 cm to 1e-5 cm by @blakewalters in [#852](https://github.com/nrc-cnrc/EGSnrc/pull/852)
* Add SAD back to particle Z before DOSXYZnrc phsp scoring by @blakewalters in [#854](https://github.com/nrc-cnrc/EGSnrc/pull/854)
* Fix a flurznrc bug reading the SLOTE parameter by @rtownson in [#871](https://github.com/nrc-cnrc/EGSnrc/pull/871)
* Add check for maximum number of particles to addphsp by @blakewalters in [#729](https://github.com/nrc-cnrc/EGSnrc/pull/729)
* Fix `ReadCT_DICOM()` to work with slices of arbitrary size by @mpayrits in [#717](https://github.com/nrc-cnrc/EGSnrc/pull/717)
* Update compiler flags to require c++14 standard by @ftessier in [#703](https://github.com/nrc-cnrc/EGSnrc/pull/703)
* added -mcmodel=medium as a default compiler flag by @crcrewso in [#725](https://github.com/nrc-cnrc/EGSnrc/pull/725)
* Fix BEAMnrc synchdmlc component module bugs by @blakewalters in [#878](https://github.com/nrc-cnrc/EGSnrc/pull/878)
* Add the dirt density file used by icrm-hpge-example by @rtownson in [#721](https://github.com/nrc-cnrc/EGSnrc/pull/721)
* Add checks for gcc version when setting the default c++ standard by @rtownson in [#899](https://github.com/nrc-cnrc/EGSnrc/pull/899)
* Fix git branch logging and egs_home vs HEN_HOUSE code comparisons by @rtownson in [#898](https://github.com/nrc-cnrc/EGSnrc/pull/898)
* Use position/direction sampling from base source for radionuclide sources by @ftessier in [#896](https://github.com/nrc-cnrc/EGSnrc/pull/896)
* Fix #904: avoid gcc -mcmodel flag on macos systems by @ftessier in [#905](https://github.com/nrc-cnrc/EGSnrc/pull/905)
* Option: output sparse binary dose file instead of 3ddose in DOSXYZnrc by @marenaud in [#405](https://github.com/nrc-cnrc/EGSnrc/pull/405)
* Fix egs++ 3ddose output and change getMass to getVolume by @MartinMartinov in [#759](https://github.com/nrc-cnrc/EGSnrc/pull/759)
* Fix mlce comment by @blakewalters in [#931](https://github.com/nrc-cnrc/EGSnrc/pull/931)
* Fix logging of git hash and compile time for BEAMnrc by @rtownson in [#915](https://github.com/nrc-cnrc/EGSnrc/pull/915)
* Add some minor documentation about input loops by @rtownson in [#909](https://github.com/nrc-cnrc/EGSnrc/pull/909)
* Fix configure_c++ on macOS by @mchamberland in [#908](https://github.com/nrc-cnrc/EGSnrc/pull/908)
* Fix #894: revert egsphant to egs_brachy encoding by @ftessier in [#895](https://github.com/nrc-cnrc/EGSnrc/pull/895)
* Implement EGS_Mesh geometry for simulation inside CAD models by @mxxo in [#887](https://github.com/nrc-cnrc/EGSnrc/pull/887)
* Add 3ddose_tools as a third-party submodule by @ftessier in [#906](https://github.com/nrc-cnrc/EGSnrc/pull/906)
* Fix various small issues ahead of release by @ftessier in [#893](https://github.com/nrc-cnrc/EGSnrc/pull/893)
* Fix #945, #804: egs_chamber examples don't run by default by @rtownson in [#952](https://github.com/nrc-cnrc/EGSnrc/pull/952)
* Run astyle on egs++ before release by @ftessier in [#954](https://github.com/nrc-cnrc/EGSnrc/pull/954)
* A generic fluence scoring ausgab object (AO) by @mainegra in [#836](https://github.com/nrc-cnrc/EGSnrc/pull/836)
* Fix #949: compiler errors of egs_mesh on mac by @rtownson in [#950](https://github.com/nrc-cnrc/EGSnrc/pull/950)
* Fix photonuclear cross section biasing when using cross section enhancement by @ftessier in [#958](https://github.com/nrc-cnrc/EGSnrc/pull/958)
* Merge branch develop into master for 2023 release  by @ftessier in [#965](https://github.com/nrc-cnrc/EGSnrc/pull/965)
* Fix egs_cbct and egs_fac compilation errors for v2023 release by @ftessier in [#968](https://github.com/nrc-cnrc/EGSnrc/pull/968)

## EGSnrc 2021

Listed below are the most notable changes introduced in [EGSnrc 2021](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2021), released on 18 April 2021. For the detailed list of changes, browse the corresponding [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/v2021) or use the terminal command `git log v2020..v2021`. You may also review the full list of preceding [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?q=is%3Aissue+is%3Aclosed+updated%3A%3C%3D2021-04-15) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed+updated%3A%3C%3D2021-04-15).

| EGSnrc core
|:------------------------------------------------------------
| [#628](https://github.com/nrc-cnrc/EGSnrc/pull/628) Add a new set of egs-parallel scripts to launch jobs on a scheduler or a multi-core computer
| [#588](https://github.com/nrc-cnrc/EGSnrc/pull/588) Add a uniform run control object to launch parallel jobs without a lock file
| [#499](https://github.com/nrc-cnrc/EGSnrc/pull/499) Reduce lock file race condition with random delay between parallel jobs

| egs++
|:------------------------------------------------------------
| [#683](https://github.com/nrc-cnrc/EGSnrc/pull/683) Add a lattice geometry to effectively tile a region with a sub-geometry.
| [#645](https://github.com/nrc-cnrc/EGSnrc/pull/645) Fix the dose normalization in egs++ 3ddose output
| [#622](https://github.com/nrc-cnrc/EGSnrc/pull/622) Add splitting variable in egs_chamber to avoid overloading `latch` for splitting
| [#610](https://github.com/nrc-cnrc/EGSnrc/pull/610) Fix egs_kerma (forced-detection bug) and expand its capabilities
| [#600](https://github.com/nrc-cnrc/EGSnrc/pull/600) Expand environment variables in egs++ strings
| [#592](https://github.com/nrc-cnrc/EGSnrc/pull/592) Add an egs_circle_perpendicular shape to help model moving collimated sources
| [#583](https://github.com/nrc-cnrc/EGSnrc/pull/583) Preload include files in egs++ inputs to fix references to included geometries
| [#492](https://github.com/nrc-cnrc/EGSnrc/pull/492) Add the egs_phd application to compute pulse height distribution

| BEAMnrc and DOSXYZnrc
|:------------------------------------------------------------
| [#662](https://github.com/nrc-cnrc/EGSnrc/pull/662) Fix DOSXYZnrc phase space output with photon splitting
| [#633](https://github.com/nrc-cnrc/EGSnrc/pull/633) Allow up to 95 egsphant media in ctcreate and DOSXYZnrc, using ascii characters
| [#621](https://github.com/nrc-cnrc/EGSnrc/pull/621) Add sub-threshold fluorescence to DOSRZnrc kerma
| [#587](https://github.com/nrc-cnrc/EGSnrc/pull/587) Relax leaf cross section dimensions restrictions
| [#586](https://github.com/nrc-cnrc/EGSnrc/pull/586) Fix CHAMBER component module dose zone numbering

| Mortran applications
|:------------------------------------------------------------
| [#620](https://github.com/nrc-cnrc/EGSnrc/pull/620) Fix bug in D/Dmax output of SPRRZnrc
| [#598](https://github.com/nrc-cnrc/EGSnrc/pull/598) Upgrade the g application and provide documentation for it


## EGSnrc 2020

Listed below are the most notable changes introduced in [EGSnrc 2020](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2020), released on 31 January 2020. For detailed information, browse the corresponding [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/v2020) or use the terminal command `git log v2020`. You may also review the list of preceding [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?q=is%3Aissue+is%3Aclosed+updated%3A%3C%3D2020-01-31) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed+updated%3A%3C%3D2020-01-31).

| EGSnrc Core
|:------------------------------------------------------------
| [#547](https://github.com/nrc-cnrc/EGSnrc/pull/547) Increase array size defaults, decrease EPSEMFP and EPSGMFP to 1e-8 cm
| [#503](https://github.com/nrc-cnrc/EGSnrc/pull/503) Fix erroneous medium definitions due to white space
| [#536](https://github.com/nrc-cnrc/EGSnrc/pull/536) Fix an infinite loop that could occur (rarely) during annihilation

| egs++
|:------------------------------------------------------------
| [#550](https://github.com/nrc-cnrc/EGSnrc/pull/550) Add kerma calculating application, egs_kerma
| [#103](https://github.com/nrc-cnrc/EGSnrc/pull/103) Add new egs++ geometries and shapes (created originally for [egs_brachy](https://physics.carleton.ca/clrp/egs_brachy))
| [#557](https://github.com/nrc-cnrc/EGSnrc/pull/557) Fix sampling bugs for the alias table and source collections
| [#531](https://github.com/nrc-cnrc/EGSnrc/pull/531) Fix errors for prism and xyz geometries in a cd geometry
| [#525](https://github.com/nrc-cnrc/EGSnrc/pull/525) Guard against floating-point errors in identity matrix test
| [#532](https://github.com/nrc-cnrc/EGSnrc/pull/532), [#559](https://github.com/nrc-cnrc/EGSnrc/pull/559) Fix Windows PowerShell issue with .exe extension

| BEAMnrc & DOSXYZnrc
|:------------------------------------------------------------
| [#520](https://github.com/nrc-cnrc/EGSnrc/pull/520) Fix check on WRAILBOT for TARGET leaves
| [#514](https://github.com/nrc-cnrc/EGSnrc/pull/514) Allow odd number of TARGET/ISOCENTER leaves in SYNCHDMLC
| [#565](https://github.com/nrc-cnrc/EGSnrc/pull/565) Fix compilation error when BEAMnrc is compiled with EEMF macros
| [#539](https://github.com/nrc-cnrc/EGSnrc/pull/539) Fix string comparison for synchronized CM names

| GUIs
|:------------------------------------------------------------
| [#568](https://github.com/nrc-cnrc/EGSnrc/pull/568) Fix egs_view crash when viewing tracks in Windows
| [#545](https://github.com/nrc-cnrc/EGSnrc/pull/545) Remove IPARALLEL and PARNUM options from dosxyz_gui

| Miscellaneous
|:------------------------------------------------------------
| [#570](https://github.com/nrc-cnrc/EGSnrc/pull/570) Add Slurm support in parallel job submission script


## EGSnrc 2019a

Below is the change introduced in [EGSnrc 2019a](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2019a), released on 8 May 2019. This release reverts a bug introduced in EGSnrc 2019, which may cause spurious geometry errors inside egs++ conestack geometries. For detailed information, see the corresponding pull request.

| egs++
|:------------------------------------------------------------
| [#534](https://github.com/nrc-cnrc/EGSnrc/pull/534) Revert "Avoid infinite loop in conestack geometry"


## EGSnrc 2019

Listed below are the most notable changes introduced in [EGSnrc 2019](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2019), released on 11 April 2019. For detailed information, browse the corresponding [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/v2019) or use the terminal command `git log v2019`. You may also review the list of preceding [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed+updated%3A%3C%3D2019-04-11) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed+updated%3A%3C%3D2019-04-11).

| EGSnrc Core
|:------------------------------------------------------------
| [#415](https://github.com/nrc-cnrc/EGSnrc/pull/415), [#426](https://github.com/nrc-cnrc/EGSnrc/pull/426) Limit vacuum step size in magnetic field
| [#211](https://github.com/nrc-cnrc/EGSnrc/pull/211) Enhanced EM-field transport (disabled by default)

| GUIs
|:------------------------------------------------------------
| [#417](https://github.com/nrc-cnrc/EGSnrc/pull/417) Add Qt5 support to all Qt GUIs
| [#427](https://github.com/nrc-cnrc/EGSnrc/pull/427), [#476](https://github.com/nrc-cnrc/EGSnrc/pull/476) Update the egs_view GUI

| egs++
|:------------------------------------------------------------
| [#472](https://github.com/nrc-cnrc/EGSnrc/pull/472) Add radiative splitting ausgab object
| [#457](https://github.com/nrc-cnrc/EGSnrc/pull/457), [#352](https://github.com/nrc-cnrc/EGSnrc/pull/352) Fix egs++ beam source bugs
| [#454](https://github.com/nrc-cnrc/EGSnrc/pull/454) Fix tutor7pp ausgab and output bugs
| [#308](https://github.com/nrc-cnrc/EGSnrc/pull/308) Add egs++ dynamic motion of beam source (EGS_DynamicSource)
| [#418](https://github.com/nrc-cnrc/EGSnrc/pull/418) Add egs++ phase-space scoring, the egs_phsp_scoring ausgab object
| [#386](https://github.com/nrc-cnrc/EGSnrc/pull/386), [#496](https://github.com/nrc-cnrc/EGSnrc/pull/496), [#521](https://github.com/nrc-cnrc/EGSnrc/pull/521) Radionuclide source improvements
| [#481](https://github.com/nrc-cnrc/EGSnrc/pull/481) Add the egs_app template application
| [#462](https://github.com/nrc-cnrc/EGSnrc/pull/462) Fix a number of geometry errors

| BEAMnrc & DOSXYZnrc
|:------------------------------------------------------------
| [#455](https://github.com/nrc-cnrc/EGSnrc/pull/455), [#484](https://github.com/nrc-cnrc/EGSnrc/pull/484), [#519](https://github.com/nrc-cnrc/EGSnrc/pull/519) Numerous SYNCHDMLC and DYNVMLC improvements

| Miscellaneous
|:------------------------------------------------------------
| [#407](https://github.com/nrc-cnrc/EGSnrc/pull/407) Add support for fish shell in linux
| [#444](https://github.com/nrc-cnrc/EGSnrc/pull/444) Add distribution tools to a new `admin` branch
| [#428](https://github.com/nrc-cnrc/EGSnrc/pull/428) Add a getting-started manual
| [#432](https://github.com/nrc-cnrc/EGSnrc/pull/432) Change -ffast-math to -mtune=native
| [#508](https://github.com/nrc-cnrc/EGSnrc/pull/508) Fix parallel runs on Windows


## EGSnrc 2018

Listed below are the most notable changes introduced in [EGSnrc 2018](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2018), released on 18 April 2018. For detailed information, browse the corresponding [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/v2018) or use the terminal command `git log v2018`. You may also review the list of preceding [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed+updated%3A%3C%3D2018-04-18) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed+updated%3A%3C%3D2018-04-18).

| Changes and corresponding commits
|:------------------------------------------------------------
| Fix electron rest mass bug                  <br/> [1c1cdb2](https://github.com/nrc-cnrc/EGSnrc/commit/1c1cdb2)
| Implement magnetic field scaling and a source for Fano testing under magnetic fields<br/> [3b6b16c](https://github.com/nrc-cnrc/EGSnrc/commit/3b6b16c)
| Fix charged particle fluence calculation in cavity           <br/> [2d35318](https://github.com/nrc-cnrc/EGSnrc/commit/2d35318)
| Fix energy deposition artifact in the lowest energy bin in FLURZnrc <br/> [bdcd55f](https://github.com/nrc-cnrc/EGSnrc/commit/bdcd55f)
| Fix EADL atomic relaxations inconsistencies, and improve sub-threshold energy deposition   <br/> [71c6585](https://github.com/nrc-cnrc/EGSnrc/commit/71c6585), [94ce4b5](https://github.com/nrc-cnrc/EGSnrc/commit/94ce4b5), [c2d8672](https://github.com/nrc-cnrc/EGSnrc/commit/c2d8672), [ba288e0](https://github.com/nrc-cnrc/EGSnrc/commit/ba288e0), [6d487e7](https://github.com/nrc-cnrc/EGSnrc/commit/6d487e7), [af4a48a](https://github.com/nrc-cnrc/EGSnrc/commit/af4a48a)
| Fix photoelectric cross sections for elements 88 and 90 <br/> [d6dd633](https://github.com/nrc-cnrc/EGSnrc/commit/d6dd633)
| Fix uncertainty correlations in the `g` application with multiple energies<br/> [babf4de](https://github.com/nrc-cnrc/EGSnrc/commit/babf4de)
| Resolve infinite values when running EDKnrc with a spectrum source <br/> [e763851](https://github.com/nrc-cnrc/EGSnrc/commit/e763851)
| Implement a new egs++ source to model radionuclides directly from ENSDF data files <br/> [9c3cacf](https://github.com/nrc-cnrc/EGSnrc/commit/9c3cacf)
| Fix arrays and latch in egs++ iaea_phsp_source <br /> [bab2e86](https://github.com/nrc-cnrc/EGSnrc/commit/bab2e86)
| Add "renormalized" photoelectric cross sections and ICRU90 recommended values for key data **(Changes default transport parameters)** <br /> [fca7801](https://github.com/nrc-cnrc/EGSnrc/commit/fca7801) <br />
| Fix rest mass and energy in DOSXYZnrc source 20 <br /> [ca35d90](https://github.com/nrc-cnrc/EGSnrc/commit/ca35d90)
| Fix angular sampling in egs++ isotropic sources <br /> [ef7b54c](https://github.com/nrc-cnrc/EGSnrc/commit/ef7b54c)
| Fix density for RW-1 material <br /> [494daf9](https://github.com/nrc-cnrc/EGSnrc/commit/494daf9)
| Add .3ddose output to egs++ dose scoring object <br /> [7e5bf07](https://github.com/nrc-cnrc/EGSnrc/commit/7e5bf07)
| Improve cavity fluence calculation <br /> [de1717c](https://github.com/nrc-cnrc/EGSnrc/commit/de1717c)
| Fix egs++ particle tracks crash on Windows 10 <br /> [dc5c53c](https://github.com/nrc-cnrc/EGSnrc/commit/dc5c53c)

## EGSnrc 2017

Listed below are the most notable changes introduced in [EGSnrc 2017](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2017), released on 31 January 2017. For detailed information, browse the corresponding [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/v2017) or use the terminal command `git log v2017`. You may also review the list of preceding [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed+updated%3A%3C%3D2017-01-31) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed+updated%3A%3C%3D2017-01-31).

| Changes and corresponding commits
|:------------------------------------------------------------
| Fix clockwise rotation around y-axis (egs++ transformations) <br/> [0cf6670](https://github.com/nrc-cnrc/EGSnrc/commit/0cf6670) <br/>***Requires a change to egs++ input files***
| Add particle track clipping in `egs_view` <br/> [ac9661a](https://github.com/nrc-cnrc/EGSnrc/commit/ac9661a)
| Improve`egs_view` efficiency <br/> [7df6720](https://github.com/nrc-cnrc/EGSnrc/commit/7df6720), [3b5d808](https://github.com/nrc-cnrc/EGSnrc/commit/3b5d808), [1f98861](https://github.com/nrc-cnrc/EGSnrc/commit/1f98861)
| Improve`egs_view` interface <br/> [5148293](https://github.com/nrc-cnrc/EGSnrc/commit/5148293), [6f68950](https://github.com/nrc-cnrc/EGSnrc/commit/6f68950)
| Update electron rest mass                 <br/>   [1eaf898](https://github.com/nrc-cnrc/EGSnrc/commit/1eaf898)
| Fix multiple scattering coefficients      <br/>   [a93c726](https://github.com/nrc-cnrc/EGSnrc/commit/a93c726)
| Fix kerma calculation in g and DOSRZnrc   <br/>   [5ce91b4](https://github.com/nrc-cnrc/EGSnrc/commit/5ce91b4)
| Fix error in fluence in DOSXYZnrc         <br/>   [ae360a8](https://github.com/nrc-cnrc/EGSnrc/commit/ae360a8)
| Fix gas pressure input                    <br/>  [5e5bb60](https://github.com/nrc-cnrc/EGSnrc/commit/5e5bb60), [0520ca4](https://github.com/nrc-cnrc/EGSnrc/commit/0520ca4)
| Add an egs++ rounded rectangle cylinder geometry <br/> [b99e3b5](https://github.com/nrc-cnrc/EGSnrc/commit/b99e3b5)
| Implement floating-point tolerance in egs++ geometry library <br/> [104bdf3](https://github.com/nrc-cnrc/EGSnrc/commit/104bdf3)
| Add elementary examples for egs++ geometries and sources <br/> [881924d](https://github.com/nrc-cnrc/EGSnrc/commit/881924d), [c952bce](https://github.com/nrc-cnrc/EGSnrc/commit/c952bce)
| Add region labels to egs_chamber and egs_dose_scoring <br/> [f5a73d3](https://github.com/nrc-cnrc/EGSnrc/commit/f5a73d3)
| Fix egs++ geometry bugs  <br/>  [cb71367](https://github.com/nrc-cnrc/EGSnrc/commit/cb71367), [0cf6670](https://github.com/nrc-cnrc/EGSnrc/commit/0cf6670), [9ef97f1](https://github.com/nrc-cnrc/EGSnrc/commit/9ef97f1), [23763c2](https://github.com/nrc-cnrc/EGSnrc/commit/23763c2), [7c5007d](https://github.com/nrc-cnrc/EGSnrc/commit/7c5007d), [2d2d41d](https://github.com/nrc-cnrc/EGSnrc/commit/2d2d41d), [c96b43d](https://github.com/nrc-cnrc/EGSnrc/commit/c96b43d), [23e4657](https://github.com/nrc-cnrc/EGSnrc/commit/23e4657)
| Fix IAEA phase space file bugs <br/>  [214bf92](https://github.com/nrc-cnrc/EGSnrc/commit/214bf92), [6fc6704](https://github.com/nrc-cnrc/EGSnrc/commit/6fc6704), [15b2286](https://github.com/nrc-cnrc/EGSnrc/commit/15b2286), [7aba526](https://github.com/nrc-cnrc/EGSnrc/commit/7aba526), [d70e11d](https://github.com/nrc-cnrc/EGSnrc/commit/d70e11d), [cf8b24d](https://github.com/nrc-cnrc/EGSnrc/commit/cf8b24d)
| Fix bugs in EGSnrc graphical user interfaces <br/>  [1824675](https://github.com/nrc-cnrc/EGSnrc/commit/1824675), [c2cb50e](https://github.com/nrc-cnrc/EGSnrc/commit/c2cb50e), [47e2057](https://github.com/nrc-cnrc/EGSnrc/commit/47e2057), [edad0d7](https://github.com/nrc-cnrc/EGSnrc/commit/edad0d7)
| Fix and improve pegs4 and pegsless input <br/>  [1d0f21a](https://github.com/nrc-cnrc/EGSnrc/commit/1d0f21a), [4ba117b](https://github.com/nrc-cnrc/EGSnrc/commit/4ba117b), [94f66d6](https://github.com/nrc-cnrc/EGSnrc/commit/94f66d6), [b9d473e](https://github.com/nrc-cnrc/EGSnrc/commit/b9d473e), [20ff345](https://github.com/nrc-cnrc/EGSnrc/commit/20ff345)


## EGSnrc 2016

Listed below are the most notable changes introduced in [EGSnrc 2016](https://github.com/nrc-cnrc/EGSnrc/releases/tag/v2016), released on 21 January 2016. For detailed information, browse the corresponding [commit history](https://github.com/nrc-cnrc/EGSnrc/commits/v2016) or use the terminal command `git log v2016`. You may also review the list of preceding [closed issues](https://github.com/nrc-cnrc/EGSnrc/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aclosed+updated%3A%3C%3D2016-01-21) and [closed pull requests](https://github.com/nrc-cnrc/EGSnrc/pulls?q=is%3Apr+is%3Aclosed+updated%3A%3C%3D2016-01-21).

*The commit history of this release only goes back to June 2015, when EGSnrc was ported to the git revision control system.*

| Change                   | More information
|:-------------------------|:-----------------------------------
| Licence EGSnrc under AGPL 3.0 | [AGPL licence](https://github.com/nrc-cnrc/EGSnrc/blob/master/LICENCE.md)
| Port to `git` revision control system, and github | http://nrc-cnrc.github.io/EGSnrc/
| Integrate BEAMnrc into EGSnrc | no separate BEAMnrc installer
| Add *pegsless* mode to define materials by input | Chapter 7 in the [EGSnrc manual](http://nrc-cnrc.github.io/EGSnrc/doc/pirs701-egsnrc.pdf)
| Allow electromagnetic field definition by input | Section 3.14.1 in the [EGSnrc manual](http://nrc-cnrc.github.io/EGSnrc/doc/pirs701-egsnrc.pdf)
| Add parallel processing to `sprrznrc` | Commit [bddd5de](https://github.com/nrc-cnrc/EGSnrc/commit/bddd5de)
| Allow scientific notation for `ncase` in egs++ input | Commit [962f2b5](https://github.com/nrc-cnrc/EGSnrc/commit/962f2b5)
| Implement a style standard for egs++ source code | Commit [574f13e](https://github.com/nrc-cnrc/EGSnrc/commit/574f13e)
| Improve `egs_view` rendering speed | Commit [e954105](https://github.com/nrc-cnrc/EGSnrc/commit/e954105)
| Update Qt GUIs to Qt4 |
| Simplify the configuration GUI |
| Update the configuration scripts |