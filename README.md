# Hybrid Gold Cyanidation Circuit - Metallurgical Accounting Model

## Overview
This repository contains the core logic, metallurgical data architecture, and balance formulas for an 11-tank **Hybrid Gold Cyanidation Circuit (Pre-Leach + CIL + CIP)**. 

Traditional tracking tools often break down due to sampling biases or fluctuating liquid-phase assays. This model solves those inconsistencies by utilizing a **Back-Calculated Head Grade (BCHG)** methodology and synchronized cell tracking across the entire adsorption profile to deliver accurate, auditable, and actionable KPIs for plant management.

---

## Circuit Architecture & Process Zones

The sirkuit operates using a counter-current carbon movement against a forward-flowing slurry stream, distinctly segmented into three operational phases:

1. **TNK 1 - TNK 2: Pure Pre-Leaching Stage**
   * **Mechanism:** High-shear agitation and aggressive aerating/cyanidation without carbon present.
   * **Objective:** Initiates rapid gold dissolution and protects carbon from premature attrition or organic poisoning.
2. **TNK 3 - TNK 4: Active Carbon-in-Leach (CIL)**
   * **Mechanism:** Simultaneous dissolution and carbon adsorption. 
   * **Objective:** Combats potential preg-robbing elements in the ore by capturing freshly dissolved gold instantly.
3. **TNK 5 - TNK 11: Carbon-in-Pulp (CIP) Scavenger Loop**
   * **Mechanism:** Adsorption-focused kinetics; leach recovery profile reaches a plateau (variance < 1%).
   * **Objective:** Fresh, highly active carbon entering TNK 11 works backward to polish the solution, reducing soluble gold loss to trace levels before discharge to the tailing dam.

---

## Data Model & Metallurgical Formulas

To prevent calculation drift when pulling data across multiple columns, the accounting engine relies on fixed mathematical anchors:

### 1. Back-Calculated Head Grade (BCHG)
Calculated by summing the total captured product and the final tailing losses, rather than relying on unstable raw feed assays:
$$\text{BCHG} = \frac{\text{Harvested Gold Mass} + \text{Tailing Losses (Solid + Soluble)}}{\text{Total Dry Tonnes Milled}}$$

### 2. Cumulative Adsorption Recovery
Measures the cumulative efficiency of the carbon in scrubbing the liquid phase from the beginning of the sirkuit down to tank *n*:
$$\text{Cumulative Adsorption Recovery}_n = \frac{\text{Theoretical Dissolved Au} - (\text{Au in Solution}_n \times \text{Liquid/Solid Ratio}_n)}{\text{Theoretical Dissolved Au}}$$

### 3. Overall Circuit Recovery (Multiplicative Kinetics)
To guarantee consistency and bypass erratic solution assay spikes, the model uses Opsi 1 (Kinetika Perkalian):
$$\text{Overall Recovery}_n = \text{Gold Leach Recovery}_n \times \text{Cumulative Adsorption Recovery}_n$$

---

## Key Performance Indicators (KPIs) Monitored

| Metric Name | Unit | Trend Direction (TNK 1 $\rightarrow$ TNK 11) | Operational Meaning |
| :--- | :--- | :--- | :--- |
| **Leach Recovery** | % | Rises (TNK1-4) $\rightarrow$ Flattens (TNK5-11) | Total gold liberated from rock into fasa cair. |
| **Cumulative Adsorption Recovery** | % | Increasing (Closes at ~100% in TNK 11) | Mass percentage of dissolved gold secured onto carbon. |
| **Carbon Loading Grade** | g/t | Decreasing (Highest at TNK 3-5, 0 at TNK 11) | Concentration of gold attached to individual carbon grains. |
| **Overall Recovery** | % | Increasing (Final true plant yield at TNK 11) | Total net efficiency of the entire processing plant. |

---

## How to Use the Excel Sheet Data Architecture
* **Column Anchors:** Ensure that the Back-Calculated Head Grade (`$GV4`) remains absolute locked using dollar signs.
* **Row Alignment:** When mapping data for any tank, verify that the `% Solids`, `Solution Assay`, and `Solid Tail` references match that specific tank's designated column exactly.
* **Graphing:** Plot `Leach Recovery`, `Cumulative Adsorption Recovery`, and `Overall Recovery` on a single line chart to visualize the structural shift from CIL to CIP zones.
