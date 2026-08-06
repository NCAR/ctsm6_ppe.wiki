# 2026 CTSM PPE Meeting Notes

## August 6, 2026

Agenda: Thomas Kavoo (Auburn Univ.) and Brett Raczka (NCAR) provide updates and discussion on CLM contributions to [CalLMIP](https://callmip-org.github.io/)

Announcements:
- AGU Fall Meeting [session on PPEs (GC099)](https://agu.confex.com/agu/agu26/prelim.cgi/Session/280779)
- Schmidt Sciences has two open calls:
  - [VICC](https://airtable.com/appT3ucfUTeIvOdbR/pagvqfh4ZwkzCKsMT/form) (EOI due Aug 28)
  - [VESRI](https://airtable.com/appDCapaPF9M0iLQO/pagRxgvY9pCkOeaxx/form) (EOI due Sept 11)

Notes:
Links: [[calLMIP website](https://callmip-org.github.io/)] ; [[calLMIP protocol](https://github.com/callmip-org/Phase1/blob/main/Protocol/CalLMIP_Phase1_Protocol_v2.pdf)]

Thomas:
- SUFI framework from hydrology
- Using KGE by season for NEE and ET
- Weighting for seasons
- Ranking across sites
- Updating parameter bounds
- Seeing varying seasonal performance improvements
- Parameters allowed to go outside original bounds
- Interpretation of P- vs. R-factors
- Output formatting considerations for CalLMIP
- Question: calibrating to extreme conditions?
  - can somewhat be helped by metric choice 
  - related papers: https://doi.org/10.5194/hess-23-2601-2019, https://doi.org/10.5194/bg-23-263-2026

Brett:
- Assuming one PFT at site
- Pre-calibration process specific to this site
- Parameter estimation is known as “parameter augmentation” in ensemble DA
- Met forcing from site but spread from CAM DART ensemble
- Even just state estimation helps biases
- Use non-gaussian filters?
- DART rejects noisy obs which is hard with limited FLUXNET

Comments:
- No tropical sites in CalLMIP - look at needleleaf evergreen site for carbon behaviors
- No soil moisture here but would have been helpful to constrain that state first too

## May 7, 2026

Agenda: Brian Medeiros (NCAR) presents on "Initialized PPEs with CAM: workflow and preliminary results"

Announcements:
- New papers!
  - [Margiotta et al. 2026](https://doi.org/10.1111/gcb.70785): Functional Diversity in Land Surface Modeling: Where and When Does It Matter for the Terrestrial Carbon Cycle?
  - [Kavoo et al. 2026](https://doi.org/10.1029/2025JD043780): Reducing Uncertainties in Coupled Carbon‐Water Cycle Predictions — A Parameter Perturbation Ensemble Experiment at Three NEON Tower Sites in the Southeastern United States

Notes:
- CAM has >50 physics namelist parameters, more dynamical parameters
- Starting from CAM6 PPE (Eidhammer et al. 2024) to select parameters, using same ranges
- Using initialized forecasts from CESM2 S2S simulations
- Refactored CAM6 PPE code to use single CSV file with parameter info
- Notebook to generate parameter values via LHS, apply some constraints
  - maps closely to Adrianna's tool for parameter perturbations
  - difference here (from land PPEs) is that netCDF parameter files are not needed
- Staging initial conditions, filenames need to match
- Using [`--ninst`](https://esmci.github.io/cime/versions/cesm2.2/html/users_guide/multi-instance.html) option on `create_newcase`, each ensemble member uses the same executable
  - each initial condition has a case, inside a case has parameter perturbations e.g., 100 members
  - looks like 1 job with 1 wallclock time
  - job array as an alternative setup?
  - clones is an alternative, then you have separate case directories
  - running in parallel?
  - could also have all ICs use the same executable
- CAM6 physics changes since model version used for S2S forecasts, but likely minimal over 10 day forecasts
- 22 initial conditions x 100 parameter sets
- ICs are dominating total variance
- LHS setup is limiting due to sparse sampling
- CLUBB parameter showing importance for Z500 skill
- Emulator based optimization is pushing to the bounds of the parameters
- Is Z500 the right variable? Is RMSE the right metric? Should the parameter space be reduced and more densely sampled to better train the emulators? Region-specific or single column model to inform priors?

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
