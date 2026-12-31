# Roadmap

Gibi is a GTK 4 rewrite of Pynocchio. The earlier Qt versions provide
behavioral references. Each delivery is reviewed separately by the
maintainer.

## Gibi 5.0.0 release

[Gibi 5.0.0](https://github.com/mstuttgart/gibi/releases/tag/v5.0.0)
was published on December 29, 2026.
See [NEWS](../NEWS) for migration guidance and
[Features](FEATURES.md) for current limits.

- **7.4.3 — Documentation and maintenance.** Keep installation, contribution
  guidance and release notes aligned with the project.
- **7.4.4 — Interface and accessibility.** Check fullscreen controls,
  keyboard focus, screen reader feedback, contrast and adaptive layouts.
  Small windows are a design goal without a mobile support commitment.
- **7.5 — Final Flatpak review (complete for independent x86_64 distribution).**
  The packaging audit found no blockers. The source build, bundle installation
  and all nine manual checks passed before RC preparation.
- **7.6 — Release candidate validation (complete).** The maintainer approved
  5.0.0rc1 after all 16 manual functional checks passed, a period of everyday
  use and confirmation that all six stability criteria were met. No regressions
  were reported.
- **8.1 — Stable release (complete).** The maintainer approved the final
  x86_64 Flatpak after all five smoke tests passed. The standalone bundle
  includes Brazilian Portuguese translations. The published bundle, matching
  LGPL source archive and `SHA256SUMS` were downloaded and verified against
  the approved files.

## Matching sources for GitHub Releases

For each public Flatpak bundle, including public release candidates,
complete these steps.

1. Publish a supplementary archive alongside the bundle, for example
   `gibi-5.0.0-lgpl-sources.tar.gz` for 5.0.0. Include the original py7zr,
   inflate64, multivolumefile, pybcj and pyppmd source distributions.
   Preserve their filenames and verify their SHA-256 hashes against the
   Flatpak manifest for that release.
2. Provide the exact Gibi source revision, the matching Flatpak manifest,
   build files and other materials needed to rebuild with modified libraries.
   Link to the [rebuild instructions](../CONTRIBUTING.md#flatpak-development-builds)
   at that revision.
3. Include a short notice next to the download naming the five libraries,
   their LGPL-2.1-or-later license and where to find the matching sources
   and rebuild instructions.
4. Keep the sources and build materials available while the corresponding
   binaries remain available.

The technical review of PyCryptodome’s SipHash CC0 dedication is complete.
The bundle preserves the upstream notice. No redistribution blocker was found.

## Distribution priorities

Gibi continues to support independent Flatpak distribution through GitHub
Releases. The initial Flathub submission was unsuccessful. The maintainer
has deferred resubmission and may reconsider it after March 2027.

### High priority

- Prepare AUR packaging for Arch Linux.
- Verify that Flatpak automatically installs the GNOME runtime on a clean
  system.
- Simplify and document the standalone release process while preserving
  licensing obligations, matching sources, checksums and manual validation.

### Lower priority

- Build the aarch64 bundle and test it on aarch64.

## Pending interface checks on GNOME

Orca, physical touch (including hybrid input) and virtual keyboard testing
are not required for the 5.0 release.

- Check what Orca reads in English and Brazilian Portuguese. Use the results
  to decide whether page context or page change announcements need work.
- Test a physical touchscreen and switching between touch and a pointer.
  Check page selection with the virtual keyboard open.
- Check enlarged text with typical comic page counts. In virtual tests,
  five-digit counters pushed the minimum window width above 360 pixels.
- Verify selection and cancellation in the external file chooser on very
  small displays. Its frame exceeded the 360 × 294 test display, but whether
  users could reach all controls remains unverified.

## Open decisions

Applying to GNOME Circle remains a long-term consideration.

PDF support was proposed separately. Its backend and release timing
remain open. Revisit the [rarfile fork](ARCHITECTURE.md#rar-compatibility)
when the upstream fixes are available.

Earlier ideas include recent files, reading progress, bookmarks, additional
page layouts, zoom, thumbnails, rotation, image directories, adjacent
documents, export and ComicInfo.xml or MetronInfo.xml metadata. These are
candidates without a delivery commitment.
