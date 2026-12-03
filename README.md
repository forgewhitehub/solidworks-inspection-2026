<h1 align="center">Solidworks Inspection 2026 - First Article Inspection and Quality Reporting for Windows 10/11</h1>

<p align="center"><i>Solidworks Inspection 2026 is a Windows application for quality engineers who need to balloon drawings, pull tolerances, and produce inspection reports in a structured, repeatable way. It is built for manufacturing teams that work from 2D drawings and need first article inspection paperwork that holds up to audit.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat" alt="Version 2026.1"></p>

<p align="center"><img src="./assets/cover.png" alt="Solidworks Inspection 2026 on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://forgewhitehub.github.io/solidworks-inspection-2026/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Solidworks Inspection 2026

Solidworks Inspection 2026 is a first article inspection and quality reporting tool from Dassault Systemes, sold as part of the Solidworks family of manufacturing products. Unlike generic PDF annotation tools or hand-built Excel templates, it ties balloon numbering on a drawing directly to a structured characteristics table, so the numbering, the tolerance data, and the final report stay linked. Unlike standalone AS9102 form-fillers, it also generates the underlying ballooned drawing and characteristic list from the print itself.

The program was built for the workflow that follows a drawing release: an engineer receives a PDF or DWG, extracts the dimensions and tolerances that need checking, balloons them, records measured results, and issues an inspection report plus the AS9102 forms when aerospace rules apply. On Windows it reads common drawing formats, connects to measured data from CMM or manual entry, and exports reports to PDF and spreadsheet formats that sit alongside the rest of a shop's document control system.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 64-bit (version 1909 or later) | Windows 11 64-bit, current build |
| CPU | Intel Core i5 or AMD Ryzen 5, 4 cores | Intel Core i7 or AMD Ryzen 7, 8 cores |
| RAM | 8 GB | 16 GB or more |
| GPU | DirectX 11 capable, 1 GB VRAM | Dedicated GPU with 4 GB VRAM |
| Storage | 10 GB free for install and working files | SSD with 20 GB free for drawing and report archives |
| Product-specific | Solidworks Installation Manager account or standalone license key | Active subscription for AS9102 form updates and drawing format support |

## What It Does

* Reads PDF, DWG, DXF, and Solidworks drawing files and displays them in a markup workspace.
* Detects and numbers dimension callouts automatically to produce ballooned drawings.
* Extracts dimension values, tolerances, and datums into an editable characteristics table.
* Records measured values against each characteristic, either entered manually or imported from measurement data.
* Flags out-of-tolerance characteristics and summarizes pass and fail counts per drawing.
* Generates inspection reports as PDF with the ballooned drawing, characteristic table, and results side by side.
* Produces AS9102 first article inspection forms populated from the same characteristic data.

## Why It's Useful

A released drawing is a dense page of callouts, and someone has to decide which ones need measuring. Doing that by hand means reading every dimension, retyping it into a spreadsheet, and redrawing balloons in a PDF editor, which is where numbering mistakes and missed tolerances creep in. Solidworks Inspection 2026 takes the drawing as its starting point, so the balloon on the page and the row in the table are the same record and cannot drift apart.

The bigger problem shows up at audit time. When a customer or registrar asks how a characteristic was verified, a folder of annotated PDFs and loose spreadsheets is slow to defend. Keeping the ballooned drawing, the measured results, and the AS9102 forms in one linked project means a reviewer can trace a single dimension from the print to the form without hunting through files.

It also helps when a drawing revises. Instead of rebuilding the inspection package from scratch, you reopen the project, compare the new revision, and carry forward the characteristics that did not change. For shops running several first articles a month, that saved rework adds up to more than the software costs.

## Getting Started

1. Run the installer from the Solidworks Installation Manager, choose Solidworks Inspection as the product, and complete activation with your license key.
2. Open the program and go to Tools > Options > File Locations to point the drawing and report folders at your controlled document drive.
3. Create a new project with File > New Inspection Project, then add a released drawing by choosing File > Add Drawing and selecting the PDF.
4. Click Auto Balloon in the Inspect toolbar to generate numbered callouts, then review the characteristics table and correct any callouts the automatic pass missed.
5. Enter a measured value for the first characteristic, save the project, and click Generate Report to confirm the PDF output renders with the ballooned drawing and results table.

## Common Tasks

**Balloon a drawing and build the characteristics list.** Add the drawing to a new project, click Auto Balloon, then work down the table correcting or merging callouts. Each balloon you adjust updates the matching row immediately.

**Import CMM results against a ballooned drawing.** Open the Import Results dialog, map the incoming measurement columns to the characteristic numbers, and confirm the match. Out-of-tolerance values are highlighted in the table as soon as the import finishes.

**Produce an AS9102 first article package.** With characteristics and results complete, choose Reports > AS9102 and select the forms your customer requires. The forms pull directly from the project data, so field 11 characteristic accountability matches the inspection table exactly.

**Carry an inspection forward to a new drawing revision.** Open the existing project, use File > Update Drawing to load the revised print, and accept or reject each changed characteristic. Unchanged balloon numbers and results are retained.

## FAQ

### Does Solidworks Inspection 2026 require a full Solidworks CAD license?

No. It runs as a standalone product and can read PDF, DWG, and DXF drawings without a CAD seat. A Solidworks CAD license is only useful if you also want to open native Solidworks drawing files directly.

### Can I edit the AS9102 forms after they are generated?

Yes. Generated forms open in an editable form view where you can correct header fields, add remarks, and adjust characteristic references before exporting the final PDF.

### How does the program handle a drawing with hundreds of callouts?

Auto Balloon processes the full sheet, and the characteristics table supports filtering and sorting so you can work through large drawings in sections. You can also exclude callouts from inspection without deleting them, which keeps the ballooned drawing complete.

### What happens to my projects if I stop renewing the subscription?

Saved projects remain readable and reports can still be exported. Subscription lapse mainly affects access to updated drawing format support and revised AS9102 form templates.

## Notes

Solidworks and Solidworks Inspection are trademarks of Dassault Systemes SolidWorks Corporation. This page is an independent informational resource and is not published by or affiliated with Dassault Systemes.