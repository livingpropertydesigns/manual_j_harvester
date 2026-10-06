# LPD Manual J Climate Harvester
**Quick Start Guide** — June 2026

**For mid-level Vectorworks-certified BIM draftsmen**

---

### What You Get
- Live web app that pulls real NOAA/ASHRAE climate data for any U.S. location
- Clean single-row CSV formatted for Vectorworks `manual_j_dataset` worksheet
- Professional Manual J + Manual S templates with 2024 IECC values
- Slab-on-grade section with current F-Factor method
- Named ranges and formulas ready for expansion (Sentinel + Marionette coming)

---

### Fastest Way (Recommended)

1. Go to: **https://lpd-climate-harvester.streamlit.app/**
2. Enter project ZIP code or lat/long
3. Click **Download CSV for Vectorworks**
4. In Vectorworks: **File → Import → CSV** → select the file
5. Import into your existing **`manual_j_dataset`** worksheet (replace or append)
6. Your Manual J and Manual S worksheets populate automatically via VLOOKUP

---

### Vectorworks Workflow

| Step | Action | Result |
|------|--------|--------|
| 1 | Import CSV into `manual_j_dataset` | Climate values (heating_99, cooling_1, grains_diff, iecc_zone, ground temps, etc.) available |
| 2 | Open your Manual J worksheet | All climate data pulls automatically via VLOOKUP |
| 3 | Review Manual S | Equipment oversizing % + clear **PASS / FAIL** per ACCA guidelines |
| 4 | (Optional) Add slab perimeter | New 2024 IECC-compliant slab-on-grade section calculates edge loss |

---

### Key Features Already in the Template
- **Slab-on-Grade**: R-10 / 3 ft perimeter (2024 IECC Zone 4B default) with F-Factor method
- **Heating & Cooling Loads**: Clean subtotals ready for equipment selection
- **Named Constants**: `Sensible_Heat_Factor` (1.08), `Latent_Moisture_Factor` (0.68), `Diversity_Factor` (0.7)
- **Compliance Flags**: Oversizing checks and IECC alignment notes

---

### Next Steps
- Try the live harvester on a real project
- Share feedback (especially any edge cases or missing fields)
- Marionette node in development — will pull climate data directly after geolocating a stake

**Questions or feedback?**  
Use the contact form on the LPD site or reply in the Vectorworks Community thread.

**Live Harvester**: https://lpd-climate-harvester.streamlit.app/  
**GitHub + Full Docs**: https://github.com/livingpropertydesigns/lpd-climate-harvester

*Built for the Vectorworks community by Living Property Designs*