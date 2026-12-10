# Project BAYANI

**Barangay Analytics for Youth, Assistance, Needs, and Intervention**  
*Community Priority Map & “What If?” LGU Budget Simulator — Municipality of Ibajay, Aklan (35 Barangays)*

An offline-ready, explainable Local Government Unit (LGU) decision-support web application built for **PSA KomuniAksyon · IDEA CTRL: CBMS Innovation Challenge (2026)** by **Team BAYANI** (Aklan State University – Ibajay Campus).

## Features

- **35-Barangay Interactive Priority Map (Ibajay, Aklan):** Built with official NAMRIA/PSGC barangay boundaries (`0600406000`), supporting zoom/pan, hover tooltips, barangay deep-dive inspection, and live map layers (*Priority Tiers*, *Funded Reach*, and individual CBMS Form 2 pillars).
- **“What If?” LGU Budget Simulator:** Test any municipal community program budget (default `₱5,000,000`) across **Scenario A (Livelihood 40/30/20/10)**, **Scenario B (Balanced 25/25/25/25)**, **Youth & Social (20/15/35/30)**, or custom auto-balancing sliders under **Priority Waterfall** or **Proportional Tier 1–2** targeting rules.
- **Scenario Outcomes & Uniform 1/35 Comparison:** Quantifies barangays funded, household assistance slots delivered, municipal CBMS deficit reduction, and Tier 1–2 efficiency gain vs. a traditional uniform `1/35` per-barangay split.
- **Transparent 35-Barangay Audit Ledger & Calibration:** Zero black-box scoring (`BPS = wL·L + wW·W + wE·E + wS·S`, min-max normalized `0–100`), live-editable government unit costs (`₱/HH`) and BPS weights, CSV template download, local anonymized PSA CBMS Form 2 CSV import (RA 11315 & RA 10173 compliant — zero PII), and one-click summary export.

## Usage

- **Live (GitHub Pages):** Enable GitHub Pages from **Settings → Pages → Deploy from branch (`main` / root)** to serve `index.html` at `https://ranled.github.io/project_bayani/`.
- **Offline / Local:** Open `index.html` (or `Project_BAYANI_Simulator.html`) directly in Chrome or Edge — zero servers or recurring fees required.

## Data Notice

By default, the simulator opens in **Demo CBMS Data** mode using official PSA 2020 CPH barangay names/populations and illustrative pillar rates for demonstration. Open **Data & calibration** inside the app to download the 35-barangay CSV template and import verified anonymized PSA CBMS Form 2 aggregates.

## Team

- **Participants:** Raian Lee D. Vallejo, Zinny Jane R. Catayoc
- **Institution:** Aklan State University – Ibajay Campus
- **Adviser:** Mr. Jess Masula
