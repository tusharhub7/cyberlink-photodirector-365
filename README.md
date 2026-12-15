<h1 align="center">Cyberlink Photodirector 365 - AI Photo Editing Suite on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-44cc11?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Cyberlink Photodirector 365 - photo editing software, AI exposure correction, blemish removal, color grading tools</i></p>

<p align="center"><img src="./assets/cover.png" alt="Cyberlink Photodirector 365 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://tusharhub7.github.io/cyberlink-photodirector-365/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## What's new in the latest release

* Added AI Sky Replacement to the Edit module, with automatic horizon detection and mask refinement for JPG, PNG, and 16-bit TIFF files.
* Fixed an issue where the Exposure panel reset to zero when switching between RAW files from different camera bodies in the filmstrip.
* Improved export speed for batches of 50 or more photos by reusing the preview render pipeline instead of rebuilding it per file.
* Updated the bundled camera profile database to include 2026 mirrorless models and refreshed lens correction data for 41 additional lenses.
* Removed the legacy Express Edit toolbar from the workspace; quick fixes now live in the right-hand Adjustment panel.

## Recent releases

| Version | Date | Highlights |
| --- | --- | --- |
| 2026.2 | 2026-02-10 | AI Sky Replacement, faster batch export, new camera profiles |
| 2026.1 | 2026-01-14 | RAW engine update, blemish brush undo stack, GPU memory fixes |
| 2025.4 | 2025-11-19 | Portrait retouch sliders, HEIC import, color gradient mask |
| 2025.3 | 2025-09-23 | Lens correction panel, XMP sidecar sync, print layout fixes |
| 2025.2 | 2025-07-08 | Noise reduction pass, thumbnail cache rebuild, dark theme contrast |

## Core features
​
* AI-assisted exposure correction with automatic highlight and shadow recovery on RAW and JPG imports.
* Color grading tools including white balance picker, HSL sliders, and split toning in the Adjustment panel.
* Blemish and spot removal brush with content-aware fill for skin retouching and dust cleanup.
* Portrait retouch sliders for skin smoothing, eye enhancement, and face shape adjustment.
* Batch processing queue that applies presets, watermarks, and resize rules across selected photos.
* Layers and masks workspace with blend modes, gradient masks, and brush-based local adjustments.
* Non-destructive edit history stored per photo, with XMP sidecar support for Lightroom interoperability.
* Export presets for JPG, PNG, TIFF, and HEIC, including sRGB and Adobe RGB color space options.

## Migration from previous versions
​
Version 2026.2 changes how edit history is stored: sidecar data now lives in the per-user AppData folder instead of next to the source image, so read-only network folders no longer block saves. The legacy Express Edit toolbar has been removed, and any custom presets built around its one-click buttons need to be re-saved through the Presets panel. Camera profile lookups also moved to the new database format.

Before upgrading, open File > Export > Backup Library to write a `.pdlbackup` archive of your catalog, presets, and edit history to a local drive. After installing 2026.2, run File > Import > Restore Library and point it at that archive; the importer converts old sidecar records automatically and reports any presets it could not map.

## FAQ

### Does PhotoDirector 365 still open catalogs created in version 2025?

Yes. On first launch after the update, 2026.2 detects older catalogs and runs a one-time conversion that keeps albums, ratings, and edit history intact. Converted catalogs cannot be reopened in 2025 builds, so keep the backup archive until you are satisfied with the upgrade.

### How do I restore a photo I edited in an older version if the sidecar is missing?

Open the photo and check the History panel; cached edit steps are still available for images that were opened at least once after the catalog conversion. If the panel is empty, reapply a saved preset from the Presets panel and export again.

### Where did the Express Edit toolbar go?

It was removed in 2026.2. The same one-click operations (auto tone, auto color, straighten) are now at the top of the right-hand Adjustment panel and can be assigned keyboard shortcuts through Edit > Keyboard Shortcuts.

### Can I keep using PhotoDirector 365 while a batch export is running?

Yes, but preview rendering will be slower during the export. To avoid memory pressure on machines with 8 GB of RAM, close other photo-heavy applications and let the batch finish before opening large RAW files.

## Notes

CyberLink, PhotoDirector, and the PhotoDirector logo are trademarks of CyberLink Corp. This page documents release history for CyberLink PhotoDirector 365 on Windows and is not affiliated with or endorsed by CyberLink Corp.

<!-- m:2a536db85f -->

