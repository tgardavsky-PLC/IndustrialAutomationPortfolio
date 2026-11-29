# Critical Fault Handling — Anonymized Logic Overview

This document describes the critical-fault handling structure visible in the available DetStudio Ladder Logic screenshots and variable/alias tables.

It is a functional reconstruction, not a copy of the original PLC source code. Proprietary implementation details, exact timer settings, addresses and customer-specific information are omitted.

## Purpose

The PLC application evaluates selected safety and equipment fault signals and combines them into a critical-fault status. The project also distinguishes critical faults from non-critical faults.

## Evidence visible in the project

The available Ladder Logic screenshot shows a group titled "Poruchy kotelny: Kritické a nekritické" and a section titled "Havárie".

Related variables and aliases include:

| Signal / alias | Meaning shown in the project |
|---|---|
| `@FK0A` | Gas and CO detection — first stage |
| `@FK1A` | Gas and CO detection — second stage |
| `@Testat` | Emergency-temperature thermostat is not in alarm |
| `@LKOQK` | Boiler room is not flooded |
| `@EPS` | EPS — no fault |
| `@Dopl_Zar` | Supplementary equipment — no fault |
| `@K3_K1_POR` | Boiler 1 fault |
| `@K3_K2_POR` | Boiler 2 fault |
| `@K3_MC1_POR` | MC1 pump fault |
| `@K3_VZT_POR` | Ventilation fan fault |
| `Poruch_krit` | Critical-fault status variable |
| `Poruch_nekr` | Non-critical-fault status variable |

The Ladder Logic screenshot also shows timer blocks associated with fault detection and OR logic combining fault conditions. The available screenshots do not establish every timer preset or the complete behavior of every branch.

## Functional sequence

1. The PLC reads digital status and fault inputs.
2. Selected fault conditions are evaluated, including timed conditions visible in the Ladder Logic.
3. The logic combines relevant conditions using OR operations.
4. The application provides separate critical and non-critical fault status variables.
5. The project maps the critical-fault status to a relay-scheme output, as indicated by the variable comment.

## Simplified functional diagram

```mermaid
flowchart TD
    INPUTS["Digital safety and equipment signals"]
    GAS["Gas / CO detection stages"]
    TEMP["Emergency-temperature status"]
    FLOOD["Flooding status"]
    EQUIP["Equipment fault signals"]
    TIMERS["Timed fault evaluation"]
    LOGIC["Fault-combination logic"]
    CRIT["Critical fault status"]
    NONCRIT["Non-critical fault status"]
    RELAY["Critical-fault relay output"]

    INPUTS --> GAS
    INPUTS --> TEMP
    INPUTS --> FLOOD
    INPUTS --> EQUIP
    GAS --> TIMERS
    TEMP --> LOGIC
    FLOOD --> LOGIC
    EQUIP --> LOGIC
    TIMERS --> LOGIC
    LOGIC --> CRIT
    LOGIC --> NONCRIT
    CRIT --> RELAY
```

## Scope and limitations

- This diagram communicates the functional organization only; it is not a rung-by-rung reproduction of the original Ladder Logic.
- The exact classification of every individual fault as critical or non-critical must be checked against the complete original program. Variable names alone are not sufficient to reconstruct all classification rules.
- Timer presets, signal polarity, wiring, I/O addresses and detailed reset/acknowledgement behavior are not specified here.
- No safety certification or safety-integrity claim is made.

## Confidentiality

This is an anonymized portfolio explanation based on selected project evidence. It does not include original source files, complete proprietary logic, customer identifiers or site-specific configuration.



3. Uložení
Commit message:

Add anonymized critical fault handling overview

Až bude soubor uložený, pošli screenshot. Potom ho propojíme s hlavním README.

Důležitá věc: schéma je záměrně funkční rekonstrukce, nikoli tvrzení, že známe přesné pořadí a klasifikaci všech větví původního programu. Tím zachováme technickou důvěryhodnost portfolia.
