
# Automated Pet Feeder — Problem-Solving Process (Part 1) + AI Agent (Part 3)

A low‑cost, programmable pet feeder for cats/dogs. This repo contains the problem analysis, data tables, flowchart, word‑based code, test cases, and the AI‑assisted reflection/artifacts.

## Overview
- Dispenses scheduled portions
- Monitors food dispensed/consumed
- Alerts on errors (empty hopper, jam, not eaten)
- Designed for simple, low‑cost hardware

## Repo Structure 
```
Step1_Analysis/
  pet_feeder_block_diagram.drawio
  pet_feeder_block_diagram.png
Step2_Data/
  pet_feeder_data_tables.xlsx
  pet_feeder_outputs_table.xlsx
Step3_Flowchart/
  pet_feeder_flowchart.drawio
  pet_feeder_flowchart.png
  step3_flowchart_compatible.puml
Step4_WordCode/
  Step4_Word_Code.docx
Step5_Tests/
  Step5_Test_Cases.xlsx
  Step5_Test_Writeup.docx
Part3_AI/
  Part3_AI_Reflection.docx
  hardware_bom.xlsx
```

## System Architecture
See `Step1_Analysis/pet_feeder_block_diagram.png` (Draw.io source included).

## Algorithm & Flowchart
- Step‑by‑step logic is in **Step 3** and mirrored in **Step 4 (Word Code)**.
- Flowchart files: `Step3_Flowchart/pet_feeder_flowchart.drawio` and exported PNG.
- PlantUML included for portability: `Step3_Flowchart/step3_flowchart_compatible.puml`.

## Word Code (Implementation Plan)
Plain‑English “code” describing the logic and thresholds. See `Step4_Word_Code.docx`.

## Testing
- Test cases and results in `Step5_Tests/Step5_Test_Cases.xlsx`
- Summary write‑up in `Step5_Tests/Step5_Test_Writeup.docx`

## Hardware (for future implementation)
A practical, low‑cost path is outlined in `Part3_AI/hardware_bom.xlsx`. Typical choices:
- MCU: ESP32 DevKitC or Arduino Uno
- RTC: DS3231
- Bowl sensor: Load cell (1–5 kg) + HX711 amplifier
- Dispenser: Metal‑gear servo (e.g., MG996R) with printed/laser‑cut gate or auger
- Hopper level: Ultrasonic (HC‑SR04) or lever limit switch
- Alerts: Buzzer + status LED(s)
- Power: 5V/2A supply (and/or buck converter), fuse for safety

## AI Agent Usage (Part 3)
I used an AI agent to (a) improve the Word Code readability/structure, (b) propose a realistic hardware BOM, (c) outline a README, and (d) discuss ethics/limitations. Reflection is in `Part3_AI/Part3_AI_Reflection.docx`.

### Reproducing the AI prompts
- “Improve my word‑based code for readability.”
- “Suggest real hardware components to implement this system.”
- “Write a README.md for my GitHub repo.”
- “What are the ethical issues/limitations of automated pet feeders and how to mitigate them?”



## How to Export from Draw.io
- Open `.drawio` → File → Export As → PNG/PDF → include in report and repo.


