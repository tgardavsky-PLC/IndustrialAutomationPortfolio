# Operational Data Archiving

## Overview

The PLC application includes a mechanism for archiving selected operational data.

The available source-code excerpt shows periodic archiving of a filtered temperature value together with its associated time information.

## 1. Periodic Archiving Trigger

The application uses the `SyncMark` function to manage the timing of the archiving cycle.

The function updates the `Archivuj` flag, which is used to trigger the archiving operation.

## 2. Archiving Process

The `SyncArch` function stores the selected operational value and its associated time information.

The available source excerpt shows:

- `KOT3_TVAN_AI` — filtered current temperature value
- `Arc_Teplota` — archived temperature values
- `Arc_Time` — associated time information
- `Arc_Index` — archive index
- `Archivuj` — archiving trigger

## 3. Main PLC Functions

| Function / variable | Description |
|---|---|
| `SyncMark` | Timing control for the archiving cycle |
| `SyncArch` | Archiving operation |
| `KOT3_TVAN_AI` | Filtered current temperature |
| `Arc_Teplota` | Archived temperature values |
| `Arc_Time` | Associated time information |
| `Arc_Index` | Archive index |
| `Archivuj` | Archiving trigger flag |

## 4. Functional Sequence

1. The timing function evaluates the archiving cycle.
2. The `Archivuj` flag activates the archiving operation.
3. The `SyncArch` function stores the selected temperature value and time information.
4. The archive index supports the archiving process.

## Scope and Limitations

This document describes only the functionality visible in the available source-code excerpt.

The complete archive storage format, retention policy, capacity, data export mechanism and retrieval interface are not established by the available evidence.

## Confidentiality

This is an anonymized technical description of a professional PLC project. Original company source files and confidential information are not included.
