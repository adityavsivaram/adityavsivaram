# Aditya V Sivaram Poduri

**Materials management and inventory control professional | 22 years across 50+ Indian infrastructure project sites | Building AI and analytics tools for supply chain decisions**

## What I Build

I build analytical frameworks and prototype AI tools that answer practical supply chain questions:

- **Where does a supply disruption actually spread, and how far?**
- **Which country flag on a shipping container hides a different beneficial owner?**
- **When should an AI purchasing recommendation be allowed to execute, and when must a human check it first?**

These questions come from 22 years of materials, inventory and procurement work on Indian infrastructure projects, where I saw supply chains break, recover and break again.

## Flagship Work

### 🚦 ODEX: AI Decision Gate for Purchasing (prototype)
A Python tool that stops an AI purchasing recommendation from executing automatically when the supplier's delivery process is unstable, using control charts (I-MR) and process capability (Cpk).

- Tested on synthetic data: 688 purchase orders across 5 suppliers
- Demonstration case: the model was 89% confident in a supplier recommendation, but the supplier's Cpk was -0.03, so the gate blocked execution and routed it to human review
- Core idea: model confidence is not process capability; check the process before acting on the model

`Python` `Statistical Process Control` `Pandas`

### 🔋 CIIP Battery Intelligence Framework (v4.1): India's Green Import Trap
India's clean energy transition may be replacing visible oil dependency with a less visible, concentrated dependency on processed battery minerals.

- **pCAM processing chokepoint:** shows how "domestic" battery manufacturing can still depend on imports at the NiSO₄ / CoSO₄ / MnSO₄ level
- **Ultimate Beneficial Ownership (UBO) risk:** a method for correcting country-of-origin misclassification in supply chain risk analysis
- **Growth chokepoint vs daily fuel risk:** the main failure mode is stranded capex, not fuel queues
- **Chemistry longevity:** argues the processing dependency persists across the shift from NMC to LFP to sodium-ion chemistries
- **J&K lithium resource classification:** the reported deposit is a G3/G4 (UNFC) inferred resource in claystone, with an estimated 13 to 20 year minimum timeline to production

`Python` `Leontief I-O` `UBO Risk Analysis` `Chart.js` `ReportLab`

### 💊 CIIP Pharma Supply Chain Intelligence (v2.0)
Applies Leontief input-output economics to Indian pharmaceutical API procurement, with a live Streamlit dashboard.

- Finding from DGCI&S import data: in FY2025-26, agrochemical buyers competing for the same organic chemical supplier pool appear to have absorbed the benefit of lower global prices, while pharma bulk drug input costs rose. Standard single-industry procurement analysis does not show this effect.

`Python` `Prophet` `Streamlit` `Pandas` `DGCI&S Data`

### Other Projects
- 📊 **Fraud Risk Dashboard:** supply chain fraud risk scoring covering logistics, profitability and anomaly detection
- 🚚 **Freight Insights:** Brazil e-commerce freight analytics covering seasonality, cost modelling and delivery network patterns

## CIIP Methodology

```
CIIP Battery Score = [(EV Demand × 0.35) + (Cross-Industry Competition × 0.40) + (Geopolitical Risk × 0.25)] × (10/3)
```

- **Basis:** Leontief input-output economics
- **Weights:** expert-calibrated; statistical validation (PCA) in progress
- **Data tiers:** Tier A (verified), Tier B (derived), Tier C (scenario)

All frameworks here are research prototypes. Synthetic or illustrative data is labelled as such.

## Background

- 🏗️ **Current role:** Deputy Manager, EDP/IS, NCC Limited (India's largest EPC/infrastructure company), with work centred on materials, inventory, procurement and cost control
- 🎓 **Education:** MS in Artificial Intelligence and Machine Learning, Scaler School of Technology (completing Feb 2027); MBA (IT); B.Com
- 📜 **Certifications:** Lean Six Sigma Green Belt (TÜV SÜD) · Advanced Business Analytics with AI, University of Oxford Saïd Business School · Google Data Analytics Professional Certificate · Supply Chain Analytics (Unilever)
- 📍 **Location:** Hyderabad, India
- ✍️ **Publishing:** India Supply Chain Signals ([indiasupplychainsignals.substack.com](https://indiasupplychainsignals.substack.com))

## Current Focus

- **CIIP v4.2:** statistical validation of CIIP weights using USGS concentration (HHI) data, UN Comtrade India imports and LME price series
- **CIIP v5.0 / India 2030 ORM:** network model (NetworkX betweenness centrality) to identify industrial chokepoints
- **SAP S/4HANA Sourcing and Procurement:** official SAP learning, in progress

## Connect

[LinkedIn](https://www.linkedin.com/in/adityasivaram) · [Substack](https://indiasupplychainsignals.substack.com)

> The question behind this work: *What second-order industrial dependencies emerge when a country electrifies?*
