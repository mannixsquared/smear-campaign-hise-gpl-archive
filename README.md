# Smear Campaign HISE GPL Archive

This repository contains the historical HISE-based Smear Campaign 1.0.0 source snapshot released under the GNU General Public License version 3.

Current JUCE-based development happens separately and is not part of this archive.

## Archived Snapshot

- Source snapshot: `v1.0.0` (`837b4de`)
- Original project lineage: HISE-based Smear Campaign
- Licence: GPLv3, see `LICENSE`

## Sanitization Notes

- Removed `azure-pipelines.yml` because it contained a personal Azure endpoint.
- Removed Finder metadata such as `.DS_Store` if present.
- Cleared an absolute local demo-audio `FileName` path from `XmlPresetBackups/smear-campaign.xml`.

## Contents

This archive keeps the HISE project metadata, scripts, DSP network, preset, UI XML, and image assets needed to inspect or rebuild the historical HISE release.
