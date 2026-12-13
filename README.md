# PROG101_FinalProject_BBIT1101F_Group5
# Smart Waste Management System for Freetown
## Project Overview
This is a PROG101 (Principles of Programming Logic and Design) group design project proposing a Smart Waste Management System for communities in Freetown, Sierra Leone. It models how residents can report waste issues—such as overflowing rubbish points, irregular collection, illegal dumping, and blocked drainage—and how authorized officers can review reports, assign collection work, and track status.
 **Project Status: ** Academic software design proposal only. This repository contains design documentation, algorithms, pseudocode, and Flowgorithm diagrams—not a live application, real-time GPS tracker, or an officially certified Digital Public Good.
## Reporting Channels
1. **Online Reporting: ** A resident with access submits report details directly.
2. **Representative-Assisted Reporting: ** A community representative enters the resident's report on their behalf with the resident's knowledge and permission, recording the representative's details and channel used.

Both channels converge into a single validation, recording, review, assignment, and status-monitoring workflow.

## Key Designed Features & Modules
- **Reporting Channel Selection: ** Supports online (`1`) and representative-assisted (`2`) paths with input validation.
- **Waste Report Entry & Validation: ** Captures resident contact info, optional representative details, location, waste category, and description, checking that required fields are not blank before saving.
- **Reference Tracking: ** Generates a report reference identifier and tracks statuses (`Pending`, `Approved`, `Rejected`, `Assigned`, `In Progress`, `Completed`).
- **Officer Review, Assignment & Monitoring: ** Supports officer verification, approval/rejection decisions, collection team assignment, and progress updates.
- **Design & Governance Alignment: ** Incorporates computational thinking, IPO analysis, modular logic, open-source principles, Digital Public Goods (DPG) alignment, and UN SDGs (SDG 3, SDG 11, and SDG 12).

## Repository Structure
- `README.md` — Project overview, structure, team details, and contributions
- `Project_Report.pdf` — Complete final project design report
- `Flowcharts/` — Flowgorithm (`PNG`) and visual flowchart files
- `Pseudocode/` — Structured pseudocode for reporting, validation, review, and assignment
- `Project_Documentation/` — Requirements analysis, IPO design, and supporting documentation
- `Meeting_Minutes/` — Group meeting records and decisions
- `Testing/` — Test cases and expected logic outcomes
- `Presentation/` — Final group presentation slides

## Course Information
- **Course: ** PROG101 – Principles of Programming Logic and Design
- **Institution: ** Limkokwing University of Creative Technology, Sierra Leone
- **Semester: ** 01 (September 2026 – January 2027)

## Group Members
1. Nyuma Sumaila
2. Mohamed Turay
3. Haja Memunatu Sesay
4. Musu Aisha Juana-Kamanda
5. Nathaniel A D Broderick
6. Mariama Dalanda Kargbo
7. Samuel Mohamed Kamara

## Contributions
- **Nyuma Sumaila: ** coordination, system flowcharts design/documentation, and repository setup
- **Mohamed Turay: ** Review the project documentations
- **Haja Memunatu Sesay: ** Wrote the abstract and problem analysis
- **Musu Aisha Juana-Kamanda: ** Wrote the third meeting minutes
- **Nathaniel A D Broderick: ** prepared the README.md document
- **Mariama Dalanda Kargbo: ** wrote the second meeting minute and advice on the project
- **Samuel Mohamed Kamara: ** presentation participant
