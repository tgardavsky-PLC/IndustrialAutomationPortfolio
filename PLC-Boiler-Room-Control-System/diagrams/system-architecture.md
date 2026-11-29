# PLC Boiler Room Control System — Functional Architecture

This diagram is an anonymized functional overview reconstructed from the available DetStudio project, source excerpts, variable tables and confirmed project details.

It is not an electrical wiring diagram or a verified hydraulic piping layout.

## System Overview

```mermaid
flowchart TB
    subgraph FIELD["FIELD DEVICES AND EQUIPMENT"]
        TEMP["Temperature measurement<br/>Ni1000 inputs"]
        PRESS["System pressure measurement"]
        SAFETY["Safety and fault inputs<br/>Gas / CO / flooding / overheating"]
        BUFFER["Buffer tank<br/>Start and stop temperatures monitored"]
        BOILERS["Condensing boiler cascade"]
        PUMP["MC1 circulation pump"]
        FAN["Two-stage ventilation<br/>Low / high speed"]
        GAS["Main gas shut-off output"]
    end
