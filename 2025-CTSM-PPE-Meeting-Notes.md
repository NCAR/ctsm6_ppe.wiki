# 2025 CTSM PPE Meeting Notes

## November 6, 2025

Agenda: Mozhgan Farahani (NCAR) presents on "Advancing Continental-Scale Hydrological Modeling: Implementation and Insights from the CONUS-SUMMA Framework"

Announcements:
- [CalLMIP](https://aimesproject.org/cal-lmip/) update from the Land Data Assimilation Workshop last week: https://www.youtube.com/watch?v=8rzbwKOvUG8
  - Calibrated Land Model Intercomparison
  - Hoping to launch first phase in mid-November: test calibration on one site
  - Community webinar coming soon
- Nina Raoult led a review paper: ["Parameter Estimation in Land Surface Models: Challenges and Opportunities With Data Assimilation and Machine Learning"](https://doi.org/10.1029/2024MS004733), just published in JAMES
- Adrianna Foster submitted FATES/CLM PPE work she presented on in September

Notes:
- Lots of packages available for parameter optimization
- Challenge to scale from single basin to large domain
- Iterative workflow for large-sample emulator
- Using CAMELS dataset across CONUS and SUMMA model
- 15 calibrated parameters with in some cases different ranges for each basin
- All running on Derecho
- Comparing performance with individual site emulators (SSE) vs. one emulator (LSE) for whole domain
- Single emulator trained across sites (LSE) tends to generalize better
- Still solving for site-specific parameter values with LSE
- Geo attributes (27 static geophysical properties) are input to the emulator, very important to the performance
- Improvement in streamflow seasonal cycle across 6 iterations, performance varies across site
- Improving observations is also ongoing work
- Cross validation work - importance of leaving sites out of sample. Even seeing a location once during training makes a big difference. Spatial out of sample is harder than temporal. Training basins are 1% of whole domain of interest!
- Size of the trained model (LSTM, tree methods) is quite large, on the order of 1GB, because it is saving more information than an NN would
- Don't have to normalize the inputs for random forest, advantage to not using NNs
- Should think about how this work/workflow merges with CLM carbon/water calibration

## October 2, 2025

No meeting this month, see you in November!

Announcements:
- [New tools](https://escomp.github.io/CTSM/users_guide/using-clm-tools/paramfile-tools.html) from Sam Rabin for working with CLM parameter files: `query_paramfile` and `set_paramfile`
- On the atmosphere side, [preprint](https://doi.org/10.5194/egusphere-2025-4341) in ACP advocating for PPEs and open to comments
- Survey on [Data Needs for Land and Earth System Modelling](https://docs.google.com/forms/d/e/1FAIpQLSdI-69s8ovobrVDw8u_n7qFM2Vy8g30YibkItQteNngbzL37w/viewform?fbzx=3382370285104949787)

## September 4, 2025

Agenda: Adrianna Foster (NCAR) presents on FATES calibration efforts. Slides are [here](https://docs.google.com/presentation/d/1JxhLeIoYV3o4wj76bwA446mMHwOtX7aELUWANPFJOLo/edit?usp=sharing)

Announcements:
- [Kennedy et al. 2025](https://doi.org/10.1029/2024MS004715) is published! CLM5 one-at-a-time ensemble paper
- LEAP-funded summer students Isa, Sarah, and Sudhanshu presented their CLM PPE work at the NCAR summer poster session, stay tuned for AGU presentations
- Recent GitHub discussions on [Python tools for working with CLM parameters](https://github.com/ESCOMP/CTSM/issues/3399) and [parameter file metadata](https://github.com/ESCOMP/CTSM/issues/3449)
- Open call for PPE meeting presentations

Notes:
- talk is the roadmap for a FATES OAAT paper
- parameters can be directly and indirectly estimated, but some are unobservable
- two PPEs with SP version of FATES and CLM, but important structural differences remain
- GSWP3 2000-2014, sparse grid, 40yr spin-up, 20yr analysis
- 204 CLM parameters, 143 FATES parameters (min/max perturbations for each)
- Need fewer FATES parameters to explain spread in GPP (relative to CLM)
- Vcmax is a big lever in both models, but spread out over more LUNA params in CLM
- for common parameters, see some larger GPP impacts in CLM potentially due to cascading impacts on soil hydrology
- state-dependence of comparing these two PPEs (e.g., different GPP regimes)
- FATES has higher WUE and BTRAN than CLM
- Rooting fraction and stomatal conductance parameters differences for some PFTs across FATES/CLM; doesn't change that much
- where BTRAN is applied also differs
- stomatal slope parameter has a large effect in coupled land-atm vs. uncoupled
- [shiny.app](https://gpxqz5-adrianna-foster.shinyapps.io/shiny_app/) is a great tool for exploration!

## May 8, 2025

Agenda: Update on CLM6 calibration efforts.

Announcements:
- Calibrated Land Model Intercomparison Project (CalLMIP) [website](https://aimesproject.org/cal-lmip/) updated with workshop recordings and draft MIP protocol.

Notes:
- Follow-up to [update](https://github.com/ESCOMP/CTSM/wiki/Meeting-Notes-2025-Science#ppe-updates--discussion-40-minutes) from CLM meeting 2 weeks ago
- Calibration focus on GPP, LAI, Veg Carbon
  - Did not include ET/LHF due to observational uncertainty (wider than PPE spread)
- Loss function: minimizing squared z-score across 3 variables and 13 biomes
- Two calibration philosophies
  1) Stay close to default: assuming defaults are "good" and also what the coupled model expects
  2) Best possible optimization: trusting parameter ranges
- Could combine the two philosophies based on individual parameters
- Here we are focused on PFT-varying parameters only (195 parameter space), with some preconditioning on 2 universal photosynthesis parameters
  - But we can/will return to universal parameters with e.g. tuning water cycle variables
  - Note relevance for [default parameter values in upcoming CESM tag](https://github.com/ESCOMP/CTSM/issues/3117)
- Using the power of differentiable emulation in TensorFlow
  - Can also use this for site-level calibration (instead of history matching)
- Visualizing parameter posteriors shows the difference in the two calibration approaches
  - In general not constraining C4 grass
  - Lots of equifinality for the given constraints
- How do we assess the choice of metric for best constraining the model? (Andy N.)
- Check ET to see impact on another (not calibrated) variable - close to default strategy keeps ET spread smaller 
- Selecting from the 1000 calibrated sets (stay close to default method) using emergent behavior metrics (e.g., WUE), then clustering in metric space, then selecting from each cluster to run 20 sparse grid tests
  - Savannas still biased low, southern Amazon still biased high in LAI (Peter and Will comments here about phenology and PFT tradeoffs)
  - Created low bias in eastern Europe LAI
  - Results are consistent across 20 tests
  - Might need to reassess metrics (e.g. spatial biome mean) vs. worrying about optimization strategy
  - Try a correlation or MAE-based metric? (Andy N.)
  - Structural and PFT limitations: increasing number of PFTs could help, and/or trying neo-Tropical vs. paleo-Tropical (Adrianna), probably need another tropical PFT (Dave)
  - Emulators are performing well on these tests
  - Sparse grid is also a significant source of error (as much as biome mean averaging), using GIMMS remapping to check this
  - Next step: run globally gridded I cases for some subset to really check sparse grid assumptions
- Plan: use "stay close to default" strategy, evaluate sparse grid, maybe reconsider biome mean metric assumption - but how to do that?
  - Is tweaking a good strategy? For reproducibility, etc.
  - Emulate per biome AND per longitudinal/latitudinal set? Already combining PFTs across biomes
  - Dave: From the coupled model perspective: ok if C4 grasses are less productive in our solution
  - Dave: Good idea to run a B case sooner rather than later with one of these, test early and often
  - Andy N.: Play around with weights in the loss function? Spatially varying parameters would be helpful, coming later (e.g., Sean's work)


## February 13, 2025

Agenda: Update on the history matching process for calibrating CLM6. Slides are [here](https://docs.google.com/presentation/d/1pwujFjf_oMzqU4qtIyBAcmUsQd1S_sHt3Ppf0uTuiLU/edit?usp=sharing)

Announcements:
- Land Model and Biogeochemistry Working Group winter meeting is happening February 24-26, [agenda](https://www.cesm.ucar.edu/events/427/agenda) is online
- Calibrated Land Model Intercomparison Project (CalLMIP) is happening March-April 2025

Notes:
- Discussed selection of which parameters to vary by PFT, see column F in [this spreadsheet](https://docs.google.com/spreadsheets/d/1_LkI00s2-V1hg0KbFLrhH3vTDjasNHK3aZkzv_vFd74/edit?usp=sharing&authuser=1)
- Discussed overall history matching strategy: i.e. waves, sample selection
- Redesigning biomes for Wave 2 to select only a few (3-4) PFTs coexisting in each biome
  - Adrianna has seen something similar work in FATES-SP mode with a "dominant PFT grid"
  - Still have the 400 gridcells from the sparse grid and need to check representativeness
  - Daniel: Treating biomes as equally important vs. weighting by GPP, for example?
  - One way to split up high carbon area would be by continent (had previously explored this biome definition)
- One benefit of the PPE/calibration work is that we highlight model structural and infrastructural deficits
- Will: What if we stop at Wave 1? Results look pretty good. What can we learn in Wave 2?
  - Linnia: we will try to calibrate based on Wave 1 PFT-based LAI, perhaps with other metrics
  - In general, trying to apply spatially targeted constraints and add parameter sets to "good" part of parameter space
- Spread across ET products means that it's not a useful constraint. Perhaps use latent heat or evaporative fraction?
  - Junjie: Even LH products are still model generated. For ET - suggest Ecostress product (not global though, 50S-50N)