# SL-FloodWatch: A Community Flood Early-Warning and Alert System for Freetown

**Module:** PROG101 Principles of Programming Logic and Design (Individual Assignment 1)
**Assignment title:** Designing Logical Solutions for Sierra Leone Community Challenges
**University:** Limkokwing University of Creative Technology, Sierra Leone
**Semester:** 01 (September 2026 to January 2027)
**Examiner:** Elijah Fullah
**Student:** [Insert Full Name] | **Student ID:** [Insert Student ID]

> This project is a **logical design only**. As required by the assignment brief, no source code is included. The solution is expressed through algorithms, pseudocode, flowcharts and modular design.

---

## 1. Problem

Flooding is one of the most frequent and destructive hazards in Sierra Leone, especially in Freetown during the rainy season (May to October). Communities built along rivers and drainage channels are flooded repeatedly, and warnings often arrive late, are hard to understand, or do not arrive at all.

**Who is affected:** residents of flood-prone neighbourhoods (especially children, the elderly and people with disabilities), traders, schools, health facilities, community leaders and disaster-response officers.

## 2. Proposed Solution

SL-FloodWatch takes three simple readings for a zone, converts them into a risk score using clear decision rules, and sends an SMS alert to registered residents.

| Stage | Description |
|---|---|
| **Input** | Zone name, 24-hour rainfall (mm), water level (cm), number of community flood reports |
| **Processing** | Validate readings (max 3 attempts), add risk points, classify the risk level |
| **Output** | Risk level, SMS alerts, authority notification (ORANGE and RED), event log, summary report |

### Risk levels

| Score | Level | Action |
|---|---|---|
| 6 or more | RED | SMS to all zone subscribers and notify authorities |
| 4 to 5 | ORANGE | SMS to all zone subscribers and notify authorities |
| 2 to 3 | YELLOW | SMS advisory to zone subscribers |
| 0 to 1 | GREEN | No SMS; event logged only |

### Scoring rules

| Factor | Points |
|---|---|
| Rainfall at or above 120 mm / 80 mm / 50 mm | 3 / 2 / 1 |
| Water level at or above 150 cm / 100 cm | 3 / 2 |
| Community reports at or above 5 | 1 |
| Zone is flood-prone | 1 |

> Thresholds are illustrative and would be calibrated with the Sierra Leone Meteorological Agency (SLMet) and local data.

## 3. Programming Logic Demonstrated

- **Computational thinking:** decomposition, pattern recognition, abstraction, algorithmic thinking
- **Variables, constants and data types:** String, Integer, Float, Boolean, List, Dictionary
- **Boolean logic:** AND, OR, comparison operators
- **Decision structures:** IF / ELSE IF / ELSE, CASE
- **Repetition structures:** WHILE, DO...WHILE, FOR, FOR EACH
- **Functions and modular design:** ten modules plus two external service calls
- **Problem decomposition:** see the module structure in the report (Section 5)

## 4. Modules

| Module | Purpose |
|---|---|
| `main()` | Controls the program and the zone loop |
| `loadZones()` | Loads registered zones and flood-prone flags |
| `loadSubscribers()` | Loads phone numbers for each zone |
| `getReadings()` | Collects and validates readings |
| `calculateRiskScore()` | Calculates the risk score |
| `determineRiskLevel()` | Converts the score to a risk level |
| `buildAlertMessage()` | Builds the SMS text (max 160 characters) |
| `sendAlerts()` | Sends SMS to each subscriber and notifies authorities |
| `logEvent()` | Records each assessment |
| `generateSummary()` | Produces the final summary |

## 5. Sample Scenarios

| Zone | Rain / Level / Reports | Score | Level | Result |
|---|---|---|---|---|
| Kroo Bay (flood-prone) | 135 / 160 / 8 | 8 | RED | 120 SMS sent; authorities notified |
| Wellington (flood-prone) | 85 / 110 / 2 | 5 | ORANGE | 85 SMS sent; authorities notified |
| Hill Station | 90 / 40 / 0 | 2 | YELLOW | 60 SMS sent |
| Goderich | 30 / 20 / 0 | 0 | GREEN | No SMS; logged only |
| Kissy | -5, -2, -10 mm | n/a | n/a | Readings rejected after 3 attempts |

*All scenario data is illustrative.*

## 6. Sustainable Development Goals

- **SDG 11: Sustainable Cities and Communities** (Target 11.5: reduce deaths and people affected by disasters)
- **SDG 13: Climate Action** (Target 13.1: strengthen resilience to climate-related hazards)
- **SDG 3: Good Health and Well-being** (Target 3.d: early warning and risk reduction)

## 7. Open Source and Digital Public Good

The rules that decide when a community is warned affect people's safety, so they should be open to inspection. The project is designed to be released under an OSI-approved licence (MIT) and could build on open tools such as Ushahidi and OpenStreetMap.

**Community contributions welcome:** translations of alert messages (Krio, Mende, Temne and others), improvements to the design, corrections to zone data and thresholds, testing, and documentation.

As a Digital Public Good, the design is accessible (works over basic SMS), open (public rules and anonymised data) and beneficial to the public (free alerts; subscriber phone numbers protected).

## 8. Repository Contents

| File / folder | Description |
|---|---|
| `Report.pdf` | Full assignment report |
| `Flowcharts.pdf` | Flowcharts A to E (separate document) |
| `flowcharts/` | Flowchart PNG images |
| `pseudocode.txt` | Pseudocode for all modules |
| `README.md` | This file |

## 9. Version Control

This repository follows the naming convention `PROG101_Assignment1_StudentName_StudentID` and was developed with regular commits using Git.

## 10. Licence

MIT Licence. See the `LICENSE` file if added.

## 11. Academic Integrity

This is an individual assignment submitted in line with the university's academic policies.
