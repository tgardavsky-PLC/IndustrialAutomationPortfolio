# SMS Alarm Notification and Communication

## Overview

The PLC application includes GSM modem communication for automatic alarm notifications and SMS-based responses to incoming requests.

The implementation uses the GSM modem functions available in the AMINI PLC environment.

## 1. GSM Modem Diagnostics

The application calls the `GSMDiag` function to retrieve modem diagnostic information:

- GSM network status
- Signal strength
- Diagnostic status

The diagnostic values are stored in PLC variables for further use.

## 2. Automatic Alarm Notification

The PLC monitors an alarm signal and detects its rising edge.

When a new alarm event is detected:

1. The application sets an internal SMS alarm request.
2. The GSM modem sends an alarm notification.
3. The notification includes a timestamp, date and alarm information.
4. The message is sent to configured recipients.

The application supports two recipient numbers.

Before sending the second message, the PLC compares the configured phone numbers to avoid sending the same notification twice to an identical number.

## 3. Transmission Status Handling

The application evaluates the GSM modem transmission status.

The logic distinguishes between:

- SMS transmission in progress
- Successful transmission
- Completion and reset of the transmission status

This allows the PLC application to manage subsequent SMS requests according to the modem status.

## 4. SMS Request and Response Handling

The program also contains logic for responding to SMS requests.

Two response mechanisms are visible in the available source excerpt:

- Sending the last received number
- Sending three received numbers together with their incremented values

The values are assembled into a matrix before the response is transmitted.

## 5. Main PLC Functions

| Function | Description |
|---|---|
| `GSMDiag` | GSM modem diagnostics |
| `SMSSend` | SMS message transmission |
| `BinDiff` | Detection of a rising-edge event |
| `Stav_Send_1` | Alarm transmission status |
| `Stav_Send_2` | First response transmission status |
| `Stav_Send_3` | Second response transmission status |
| `gsm_sms_adr1` | First configured recipient |
| `gsm_sms_adr2` | Second configured recipient |
| `gsm_sms_odes` | SMS sender/response destination |

## Scope and Limitations

This document describes the functionality visible in the available PLC source-code excerpt.

It does not specify the complete GSM modem configuration, network provider settings, retry policy or communication security mechanisms.

Original phone numbers, customer details and proprietary source files are not included.

## Confidentiality

This is an anonymized technical description of a professional PLC project. It is not a simulation or a personal training exercise.
