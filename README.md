# AIISO: Butadieen T-1001 results (concept handover package, public version 3)

**Nederlands:** zie [LEESMIJ.md](LEESMIJ.md).

This repository holds the output of **AIISO** for a fictitious test project: a 2000 m³ spherical tank for butadiene
with five pumps, a pipe rack, stair towers and an operating platform. The model was built from its own two-sheet P&ID.
There is no client data in it.

**Status: concept.** Nothing here is released for fabrication or construction. Every deliverable carries its label
(concept, indicative, informative or as-modelled), and that label applies. The package contains errors and gaps, and
that is exactly why it is here: we want to know what has to get better.

A zip of the same files is attached to the [release](../../releases).

## What we ask

Review these deliverables the way you would review the work of an engineering contractor, and tell us straight:

- What is wrong, or what would you never draw, order or build this way?
- What is filler without value?
- What is missing before you could actually work with it?

Open an issue per finding. Please name the file, and the line, spool or tag.

## New in this version

The drawings have a new house style. It applies to every isometric (per branch and per line) and every spool sheet:

- a frame with a grid reference per ISO 5457;
- a title block per ISO 7200, with the AIISO logo and MAKER "AIISO";
- a status field. It reads TER CONTROLE (for review) once a sheet has no open drawing checks. In this package every
  sheet still has open checks, so all 319 sheets read "CONCEPT, niet voor uitgifte" (concept, not for issue), with
  the number of open checks.
- a drawing number field in the bottom right corner. This project has no drawing number template yet, so the field
  reads n.t.b. (to be determined), like the owner field.
- an APPROVED (GOEDGEKEURD) field that stays empty: nothing in this package is approved.

The SVG sheets embed the AIISO Sans typeface (SIL Open Font License 1.1). The weld book shows its isometrics in the
new style. Its form pages, the views, the SU sheet, the support detail sheets and the P&ID keep their earlier frame.

## Contents

| Folder | Contents | Label | Files |
|---|---|---|---|
| 00-Overzicht | transmittal, document register, clashes, status per line, release status, model review | concept | 7 |
| 01-PID | the model as DEXPI and as a schematic | as-modelled | 2 |
| 02-Model-3D | IFC4, IFC2X3, DXF, GLB and STEP (AP242, AP214) of the full model; STEP per branch | concept, GLB informative | 58 |
| 03-Isos | isometrics per branch (PDF, SVG, DXF) and per line (PDF, SVG), and all isometrics in one PDF | concept | 334 |
| 04-PCF | PCF per branch and per line | concept | 29 |
| 05-Fabricage | spool sheets, cut and weld lists per spool, MTO per branch and per line, cut lists, weld maps and bending lists per line, weld book | concept, lists per line indicative | 442 |
| 06-Supports-en-staal | support list, support details (PDF, DXF, xlsx, csv), steel report, steel cut list, SU sheet | concept, steel report indicative | 10 |
| 08-Tekeningen-en-views | seven automatic views and 14 details (PDF, SVG, DXF), seven images (PNG) | informative | 70 |
| 09-Lijsten | line list, instrument list, valve list, equipment list, insulation and paint list, MTO, quantities, cause and effect | concept, quantities indicative | 16 |

968 files in total. The drawings and lists are in Dutch.

## What we already know

- 42 PCF files are withheld: the cut length at the small socket-weld branches is still open.
- There is no stress report. For none of the 19 lines has it been decided whether it is stress-critical, so there are
  no stress PCFs and no nozzle or anchor loads either.
- The line list rests on 209 assumptions (design and operating pressure, temperature, test pressure, fluid group,
  insulation) that no process engineer has confirmed. The weld book takes over 114 of them.
- The load is unknown at all 146 supports, and 34 supports have no detail yet. The detail library and the shoe
  dimensions are not verified. Everything in 06 stays concept until the supports engineer and the structural engineer
  agree.
- The internal check still finds 30 hard errors in the steel assemblies, such as stair stringers that are too
  slender.
- In version 1 we reported that the spherical tank platform has only one access and lacks a second escape route. We
  have not checked that again for this revision.
- On 24 isometrics an internal model id still shows in the visible text (in the material table). On two sheets a weld
  number touches a reducer.
- 13 items from the P&ID list are missing from the model: instruments (such as AT-1005), strainers (such as
  ST-1131), relief valves (such as TSV-1002) and control valve PV-1001. For three valves (HV-1121A, HV-1121B, HV-1131)
  the DN in the model differs from the P&ID.
- The views are chosen automatically, not by an engineer. Four views lack dimensions or line numbers, and the hidden
  lines on the plan view are wrong.
- In STEP and GLB, 112 parts have estimated catalogue dimensions; they are shown in their own colour. 15 reserved
  volumes are left out. In the GLB a few steel members are drawn as boxes.
- For the valves, manufacturer, datasheet and mass are still open. The equipment masses are estimates.
- There is no tie-in list, because the model has no tie-ins.
- There is no certificate matrix, no hydrotest package and no spool status yet.
- Folders 07, 10, 11 and 12 of the standard layout are empty or left out.

## What this public version leaves out

- The design review and the completeness report, because they hold internal check rules.
- The source references of catalogue dimensions and weights in the cut lists, the MTO (csv and xlsx), the PCF files
  and the quantities report. Only those fields or columns are emptied; the rest of each file is unchanged.
- The contents page and the manifests with checksums, because they refer to the parts left out. The document register
  in 00-Overzicht still lists those parts, and its checksums no longer match the files that were changed.
- Folder 12-Bron with the project bundle and the catalogue.
- The CNC files (DSTV-NC and plate DXF). They stay withheld until the structural engineer agrees.
- Any supplier variant or supplier source.
- Logs and files with a machine path.
- The DWG files. The same drawings are in the package as DXF.

Model revision: `c505551`.
