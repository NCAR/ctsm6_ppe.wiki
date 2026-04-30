# 2026 CTSM PPE Meeting Notes

## May 7, 2026

Agenda: Brian Medeiros (NCAR) presents on "Initialized PPEs with CAM: workflow and preliminary results"

Announcements:
- New papers!
  - [Margiotta et al. 2026](https://doi.org/10.1111/gcb.70785): Functional Diversity in Land Surface Modeling: Where and When Does It Matter for the Terrestrial Carbon Cycle?
  - [Kavoo et al. 2026](https://doi.org/10.1029/2025JD043780): Reducing Uncertainties in Coupled Carbon‐Water Cycle Predictions — A Parameter Perturbation Ensemble Experiment at Three NEON Tower Sites in the Southeastern United States


## March 5, 2026
[virtual only, 15 people on the call]

Agenda: Evan Margiotta (UCSB) presents on "Towards a mechanistic understanding of hydraulic parameter uncertainty"

Announcements:
- PPE work well represented at the LMWG last week
  - Slides/recordings are [here](https://www.cesm.ucar.edu/events/472/agenda)
- [CalLMIP](https://callmip-org.github.io/) phase 1a test experiment is ongoing
  - Calibration for one site
  - Protocol paper is in prep
- Foster et al. FATES/CLM PPE paper is [published in JAMES](https://doi.org/10.1029/2025MS005590)

Notes:
- Tropical rainforest large variation in hydraulic stress across CLM5 PPE
- Is reducing GPP in calibration turning up stress in tropical trees?
- PHS: kmax determines leaf water potential, which determines beta term
  - kmax is setting the balance between water and supply
- even in regions that aren't water limited (e.g., tropics), atmospheric demand can vary, and in combination with low kmax, result in variations in hydraulic stress
- can't really calibrate to beta term, but calibration to GPP can turn kmax very low
- can we come up with an observational metric that can "see pipe stress"
- relevant paper: https://www.nature.com/articles/s41561-018-0133-5
- what about changing (raising?) the min values of kmax for tropical trees, so the calibration doesn't push into this space
  - want to stick with observational values when possible
  - add some additional calibration metric to further constrain without changing parameter ranges
- plant water stress is very different in FATES. what about FATES-Hydro?
  - interest in FATES having something more similar to PHS
- how does beta impact stomatal conductance? through photosynthetic capacity, and then net assimilation drives stomatal conductance
  - looking at noon sunlit/shaded stomatal conductance values?
- medlynslope doesn't show up as important for tropical tree GPP, kind of surprising
- future FATES work to initialize model with specific trees observed at NEON sites
- what about initializing LAI via DA at these sites?
- looking at long term P vs. ET at the site, precip and snow with NEON sites
  - v4 vs. v2 data, better quality control and longer record
- infrastructure working here - `run_towers`
