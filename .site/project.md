---
schemaVersion: 1
slug: ashleys-bed
title: "Ashley's Murphy Bed"
tagline: "Parametric CNC horizontal queen Murphy bed design with interactive build guide."
why: "Building a custom horizontal Murphy bed with integrated storage meant reconciling measured plywood thickness, hardware clearances, and sheet nesting before making a single cut. I turned the parametric CAD model, cut sheets, and assembly docs into a versioned repo and web build guide."
kind: tool
tags: ["cnc", "woodworking", "cad"]
launched: 2026-09-22
links:
  repo: https://github.com/seanperkins/ashleys-bed
  other:
    - label: "Build Guide"
      url: https://seanperkins.github.io/ashleys-bed/
      primary: true
facts:
  platform: ["web", "Avid CNC"]
  tech: ["Python", "Fusion 360", "DXF"]
  builtWith: "Python CAD scripts and GitHub Pages, written with Claude Code"
---

- Designs a Rockler I-Semble horizontal queen Murphy bed with an integrated room-facing bookcase and drawer (116¾" W × 64" H × 16" D).
- Generates CAM-ready 48×96 nested DXF cut sheets adjusted to caliper-measured ¾-inch plywood stock (0.703"–0.714").
- Publishes an interactive build guide, parts list, and dimensional drawings automatically via GitHub Pages.
