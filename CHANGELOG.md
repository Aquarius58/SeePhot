# Changelog

## 1.3.0 - 2026-12-09

- Added Local ZP diagnostics to new and reopened Single Measurement results
  when enough reference stars are available.
- Aligned Single Measurement with Light Curve Gaia blend thresholds.
  Individual Single Measurement rejections now show the estimated impact
  from neighboring stars.
- Switched to the dedicated Gaia DR3 service at ARI Heidelberg and added
  VizieR failover for target-neighbor checks. Improved catalog query logging
  and kept the interface responsive during field calibration queries.
- Reused the running Siril instance for Detect Variables plate solving
  by default on macOS.
- Simplified CFA/stack batch folder selection with native multi-selection
  on macOS and Windows and pattern-based selection on Linux.
- Updated contextual Help and refreshed the README screenshots, including
  new views of the Variables and Export tabs.

## 1.2.0 - 2026-11-17

- Added pattern-based selection of direct subfolders for CFA/stack batches,
  with a preview and selectable matches.
- Recognized IRCUT and Luminance FITS filter names as L (CV), and Green
  as G (TG).
- Kept Single Measurement results, diagnostics, and exports separate
  for each target, source FITS, and filter.
- Added confirmation before replacing an existing Single Measurement,
  recovery of previous measurement files on replacement errors, and
  cleanup of outdated local exports after successful replacement.
- Skipped existing Single Measurement results in multi-target batches.
- Added HJD (UTC) to fresh and loaded Single Measurement summaries.
- Added observation date/time, filter, and full-path tooltips to the
  Single Measurement result browser.
- Enforced the selected measurement mode when loading results and hid
  light-curve plotting and binning controls for Single Measurement results.
- Updated contextual Help and the Files and folders Overview image.

## 1.0.1 - 2026-11-04

- Fixed plate-solving coordinate hints for FITS headers containing
  sexagesimal OBJCTRA and OBJCTDEC values.
- Adjusted Config observer field widths to keep labels readable.
- Updated the Config screenshot in the README.

## 1.0.0 - 2026-11-02

- Added shared observer and multi-site configuration, including site
  selection for measurements and reporting.
- Added saved airmass values to measurement results, binned results,
  AAVSO reports, and BAV single-measurement reports.
- Added a configurable VSX query magnitude limit.
- Added Overview workflow and file-location images with zoom controls,
  integrated contextual Help, and revised workflow guidance.
- Added a non-blocking check for new GitHub releases at startup.
- Improved result browsing and persistent display of the observation
  site, selected target, and result file.
- Preserved original image samples and precision during Tools plate
  solving and corrected right-ascension hints for affected FITS headers.
- Corrected CFA and stack-profiling timing for modern Seestar headers,
  using DATE-OBS and EXPTIME for exposure timing.
- Preserved source-frame identity through Siril CFA sequence splitting
  and corrected success reporting when no stacks are produced.
- Added dedicated CFA/stack batch logs and automatic use of eligible
  cleaned backgrounds during Single Measurement batches.
- Rejected mixed-filter image series before light-curve measurement.
- Preserved existing AAVSO reports when validation or writing fails.
- Added confirmation and stale-export cleanup when regenerating
  binned results.
- Expanded the release bundle with shared configuration and airmass
  modules and two Overview images.
- Updated installation instructions and standalone CFA guidance.

## 0.8.70 - 2026-10-03

- Switched Gaia DR3 target-blend queries to the ARI Heidelberg TAP
  service, retaining neighbors without BP/RP photometry and preserving
  duplicate-source and IPD quality information.
- Retry failed target-blend queries once and report incomplete blend
  evidence if both attempts fail.

## 0.8.60 - 2026-09-30

- Added Single Measurement targets from SIMBAD, Gaia DR3, or manually entered
  coordinates, with source provenance and safeguards for references and
  scientific exports.
- Added an informational field zero-point result when reference signal-to-noise
  is below the export threshold.
- Improved multiple-target batch selection and reset behavior.
- Enabled CFA channel extraction from a single frame without creating a stack.

## 0.8.40 - 2026-09-26

- Improved result browsing with VSX type display, numeric sorting, and clearer
  mode-specific result navigation.
- Made light-curve trimming safer and report when stale export files could not
  be removed.
- Added provenance for scatter-rejected frames and refined Gaia isolation and
  photometric analysis workflows.
- Improved CFA and BAV workflow handling.

## 0.8.20 - 2026-09-20

- Expanded the Main release bundle to ten scripts, adding analysis tools,
  automated CFA/stack processing, target batch processing, scientific
  light-curve binning, linearity diagnostics, and stack profiling.
- Added pause-aware and dynamic stacking workflows with improved CFA stack
  planning, recommendations, and logging.
- Added Seestar S50 Pro support and improved FITS metadata handling for newer
  Seestar firmware.
- Reworked result discovery, generated result variants, binning provenance,
  and Single Measurement workflows.
- Improved target and annulus contamination handling, measurement validation,
  and robust extremum fitting.
- Expanded the BAV workflow with optional periods, multiple extrema, comments,
  improved filenames, and more reliable result handling.
- Refined application state, contextual help, batch workflows, and
  user-facing error reporting.

## 0.4.5-pre - 2026-08-05

- Added post-measurement Gaia DR3 target-blend assessment for light curves
  and single measurements, with explicit warning and rejection outcomes.
- Applied target and annulus contamination decisions consistently, excluded
  invalid measurements from scientific plots, extremum fitting, and AAVSO
  export, and clearly marked rejected single measurements as diagnostic.
- Unified AAVSO observer-code handling across the Export and BAV tabs,
  including uppercase normalization, validation, and synchronized prefilling.
- Derived telescope and instrument information from the current result data
  and refreshed the read-only BAV display when the selected result changes.
- Improved BAV reports with a visible VSX object-page link and a fallback URL
  for older results that only contain the VSX object identifier.

## 0.4-pre - 2026-07-29

- Simplified the preparation workflow into clearer FITS preparation and
  variable-detection steps.
- Copied the current AAVSO or BAV output path to the clipboard when opening
  the corresponding website, and stopped creating empty BAV output folders.
- Separated extremum-support rejection from model fitting and added
  asymptotic-parabola, parabolic-spline, and smoothing-spline candidates.
- Selected extremum models by deterministic bootstrap timing accuracy while
  keeping residual information as a diagnostic.
- Improved extremum validation and user-facing rejection reasons for weak,
  edge-located, or insufficiently supported extrema.
- Improved the standard Photometry `Results Folder` browser with faster
  recursive scans, transient-error retries, progress and cancellation, and
  explicit warnings for unreadable paths.
- Prevented invalid piecewise-knot trials from emitting SciPy numerical
  differentiation warnings.

## 0.3-pre - 2026-07-27

- Created the private prerelease repository structure.
- Defined the initial minimal bundle for SeePhot `0.3-pre`.
