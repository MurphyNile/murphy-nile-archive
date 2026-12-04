# Hero Dome Shanghai — Mapping Simulator

- **Author:** Murphy Nile
- **Type:** Browser-based spatial previsualisation tool
- **Version in supplied file:** 1.0
- **Source and instructions:** [Live VJ Tools / Mapping Simulators](https://github.com/MurphyNile/live-vj-tools/tree/codex/mapping-simulators/mapping-simulators/hero-dome)

## Overview

A dual-channel simulator for testing visual content on Hero Dome Shanghai's main screen and overhead panel array. It connects source-canvas design with screen geometry and audience viewpoints before an on-site test.

The tool combines local image or video input, built-in demos and calibration grids, 3D and flat views, adjustable geometry, linked playback and PNG screenshot export.

## Working layout

| Channel | Source resolution | Arrangement |
| --- | --- | --- |
| Main | 10692 × 2160 px | Profiled screen with adjustable curvature |
| Top | 4320 × 5400 px | 8 × 10 array of 80 panels |

The supplied model uses a 99 m unwrapped main-screen width, 20 m screen height and 4 × 4 m ceiling panels. Curvature, height and spacing include reference-based estimates. Final dimensions and media requirements need venue confirmation.

## Practice context

This tool supports content preparation for spatial screens: checking composition, the relationship between channels, panel gaps, viewing angles and timing. It is a rehearsal and communication tool rather than a surveyed model or final calibration system.

## Run

Download the standalone HTML from the [source folder](https://github.com/MurphyNile/live-vj-tools/tree/codex/mapping-simulators/mapping-simulators/hero-dome) and open it in a browser. Load local images or browser-compatible videos for the two channels. Use reduced-resolution proxies for rehearsal; DXV MOV needs conversion.

The HTML bundles its rendering code and venue reference images. The supplied file attributes those references to “2026 HeroDome Video Pixel Map + SystemDiagram 0819”, pages 2, 3 and 6.

[Back to Tools](README.md)
