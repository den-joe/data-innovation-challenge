### Detecting Regulatory–Functional Mismatches in European PSPs

**Banca d'Italia \& Central Bank of Ireland — Innovation Data Challenge 2026**

Group 8





##### The Problem

Under PSD2, non-bank firms (EMIs, PIs) can hold lighter regulatory licences than banks while processing comparable transaction volumes. This project asks: *does a PSP's regulatory classification actually match its economic behaviour?*





##### Approach

A three-flag rule-based detection framework, validated against a Random Forest:



|Flag|What it detects|
|-|-|
|Capability Mismatch|PSPs processing instant payments despite is\_instant\_ready = FALSE|
|Scheme Incompatibility|PSPs transacting in SEPA schemes not in their declared membership|
|Regulatory–Functional Mismatch|Non-bank PSPs behaving at Credit Institution scale (peer group percentile benchmarking)|



Flags combined into a weighted composite risk score (0–100) and tiered into **Low / Moderate / Elevated / High** supervisory categories.



##### Key Findings

* 227 PSPs flagged for instant payment activity despite not declaring readiness, 426,000+ transactions, €69.4M in value
* 97% agreement between rule-based flags and Random Forest confirms interpretable rules capture genuine behavioural patterns
* A subset of non-bank PSPs operate at volumes, service breadth, and customer scale comparable to Credit Institutions with lighter regulatory obligations



###### Data

Synthetic datasets provided by the CBI/Banca d'Italia (NayaOne environment). Datasets used: D01 (transactions), D03 (settlement logs), D06 (PSPs), D08 (cross-border SEPA), D10 (consumer \& merchant profiles).

