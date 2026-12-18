# HarwellXPS Armoury for CasaXPS

Add tools to CasaXPS and get more out of it. The Armoury is a small Windows program from
[HarwellXPS](https://www.harwellxps.uk), the UK's national XPS facility. It docks your own licensed
copy of CasaXPS and runs HarwellXPS tools alongside it, with a Sample Library to keep your spectra,
samples and analyses together.

Free to use. Please read "Using it in your work" below.

## What you need

- Windows 10 or 11, 64-bit
- A licensed installation of CasaXPS (not included; the Armoury never changes Casa or its licence)
- Microsoft Edge WebView2 Runtime (already on most Windows 10/11 machines) for the in-app tools

## Install

Two downloads hold the same program and tools; choose one. Both are in [`downloads/`](downloads/) (or on SourceForge),
each with a `.sha256` file to check it against.

- **Installer** (`...-setup.exe`): installs for you only, with no administrator rights, into
  `AppData\Local\Programs\HarwellXPS Armoury`, with a Start-menu entry, an optional desktop shortcut and an uninstaller
  (Settings > Apps). Installing a newer version keeps your settings and any plugins you added.
- **Standalone** (`.zip`): nothing is installed. Extract the **whole** ZIP to a folder you can write to (for example
  `Documents\HarwellXPS Armoury`, or a USB stick) and run `HarwellXPS-Armoury.exe`. Do not run it from inside the ZIP.
  To remove it, delete the folder.

**Moving from an earlier version:** close the Armoury and CasaXPS. Run the installer, or extract the new ZIP to a **new**
folder. Start it, and in Library settings choose the Library folder you already use.

Neither needs administrator rights. If Windows shows a SmartScreen warning the first time, choose **More info**, then
**Run anyway**. Your Sample Library is a folder you choose: uninstalling or deleting the Armoury never touches it.

## What is included

| Tool | What it does |
|---|---|
| XPS Import | Opens Thermo Avantage (.VGD) folders, Kratos ESCApe (.experiment) files, NeXus beamline files, Surface Science Spectra records and VAMAS in CasaXPS, and brings in Raman and thermal (TPD, TPR, TGA, DSC, including METTLER STARe) data. Name your samples, define experimental variables and series (depth profiles, ARXPS, X-ray exposure, summed repeats, ESCApe snapshot maps with each point's x and y), and group spectra into VAMAS files. Imports a HarwellXPS report into the Sample Library |
| Peak Fitting | Fits in Casa's own document: Casa lineshapes, ties and tolerances (to other regions and to whole combined peaks too), several regions side by side and fitted together, Shirley and Tougaard backgrounds as Casa draws them. Compare with reference spectra from your Sample Library, keep fits there to reopen, and share models as files. Send to Casa puts the fit into the block |
| Spectrum Plotter | Publication figures from Casa fits: overlays, stacks, panels; SVG, PNG and Excel export |
| Correlation Analysis | Correlation and phase-model analysis of a series of spectra, from fitted components or region quantification (Bhatt, Isaacs, Liu and Palgrave, 2024), with a worked example |
| HarwellXPS Training Zone | Eight getting-started lessons, from opening a data file to a metal-and-oxide analysis: animated explanations, guided practice in a simulated CasaXPS, and a check of the work you save from CasaXPS |
| Sample Library | A folder of your own for imported spectra, samples, sessions and analyses, with each sample's compositions, physical, chemical and hazard details, and each measurement's metadata and report. On by default; choose its folder in the Library settings |

More tools are released separately and added from the Plugin manager.

## The Sample Library

- It is a folder you choose, on your own computer. Nothing in it is sent anywhere (looking up a CAS number sends that number to PubChem, when you press the button).
- Raw data is never changed. Files are copied in, checked with SHA-256 before and after copying, and
  stored read-only. **Check library** re-verifies every file at any time.
- Nothing is deleted: records are archived, and anything damaged is reported, never silently replaced.
- Avoid a folder synced by OneDrive, Dropbox, Box, Google Drive or iCloud while the library is in use.

## Plugins and safety

A copy of the Armoury only runs plugin versions HarwellXPS has approved and signed; modified or
unapproved packages are refused. `SECURITY.md` in the download describes exactly what runs, what
plugins may ask Casa to do, and what leaves your computer.

## What leaves your computer

Once per launch the Armoury fetches two small signed text files from this repository over HTTPS: the
announcement feed (occasional HarwellXPS news such as training courses; **News** in the Armoury lists
earlier ones) and the list of current plugin versions. Nothing about you or your computer is sent.
Both can be turned off in `armour.ini`.

In the Sample Library, **Look up** sends the CAS number you typed, and nothing else, to PubChem.

## Using it in your work

The Armoury and its tools are free to use. HarwellXPS is funded by EPSRC and asks that you acknowledge
it in publications that use these tools: please include one or more of the HarwellXPS grant codes
listed at [harwellxps.uk](https://www.harwellxps.uk) in your acknowledgements.

The software is provided as it is, with no warranty. Check your own results; you are responsible for
the analysis you publish.

## This repository

It holds the downloads, the plugin packages and the Armoury's announcement feed. The program itself is
distributed as a ready-to-run download.

- [`downloads/`](downloads/): released builds, each with a `.sha256` checksum
- [`plugins/`](plugins/): signed plugin packages
- [`announcements/`](announcements/): the announcement feed

## Not a Casa Software product

CasaXPS is a product of Casa Software Ltd. The HarwellXPS Armoury for CasaXPS is an independent tool
and is not made or endorsed by Casa Software Ltd.
