**English** | [Bahasa Indonesia](README.id.md)

# Sejarah Bandung (Adobe Animate)

Sejarah Bandung is an interactive animation about the history of the city of Bandung, made with Adobe Animate. It was prepared as a major course assignment ("TUBES", short for tugas besar) and presents historical material as an animated, clickable learning app with a menu, reading pages, video, and quizzes.

The interactions and animation were built directly in Adobe Animate, not with web application code.

## What the project contains

This repository holds the working files that Adobe Animate produced for the document named `TUBES SEJARAH BANDUNG`. It does not contain the original source document with its timeline and library, so the project cannot be re-opened and edited from this repository alone.

Based on the symbol names recorded in Animate's dependency cache (`bin/SymDepend.cache`), the project is organized into these parts:

- An intro animation with the title and logo.
- A main menu with buttons for Materi (study material), Quiz, Petunjuk (instructions), Informasi (credits), Musik (music on and off), and Keluar (exit).
- Study material pages, including "asal usul nama Bandung" (origin of the name Bandung), "Bandung zaman purba" (ancient Bandung), and "Bandung Lautan Api" (Bandung Sea of Fire), with a video player (`FLVPlayback`) on some pages.
- Several quiz screens with correct and wrong answer feedback and a restart button.
- An information page and a character guide, with sound effects for clicks, hovering, and correct and wrong answers.

The names above come from symbol and file names only. The animation itself was not opened or played as part of writing this README.

## Repository contents

```
META-INF/metadata.xml          # empty Animate metadata file
TUBES SEJARAH BANDUNG.xfl      # XFL document stub (contains only "PROXY-CS5")
bin/
├── 5992u73bc2.swf             # compiled Flash (SWF) output
├── 5992u73bc21.swf            # compiled Flash (SWF) output
├── 5fekc73bk1.swc             # component library (FLVPlayback video component)
├── SymDepend.cache            # symbol dependency cache
└── M *.dat                    # Animate's cached media files (images and audio)
```

## Tech stack

- Adobe Animate (XFL document format)
- ActionScript components compiled to SWF (button and video playback components)

## How to view it

The compiled `.swf` files use the Flash format, which current browsers no longer play. To view them you need a Flash-compatible player such as the standalone Flash Player projector, or an emulator such as [Ruffle](https://ruffle.rs). Re-publishing the animation requires the original Animate document, which is not part of this repository.

## Context

Academic project, a major course assignment about the history of Bandung. The cache files in `bin/` carry timestamps from November to December 2025.
