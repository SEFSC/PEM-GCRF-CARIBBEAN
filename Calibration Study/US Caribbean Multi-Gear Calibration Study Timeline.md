# Integrated Project Overview and Timeline: Implementation, Calibration, and Optimization of Optical Technologies in a Fishery-independent Survey in Puerto Rico

* **Project Period:** October 1, 2026 – September 30, 2028 (FY2027 – FY2028)  
* **Lead Organizations:** Katherine Overly, Steve Smith, Ryan Caillouet, Matthew Campbell&nbsp;  
* **Project Oversight:** Monthly coordination meetings between SEFSC, CIMAS, HJR Reefscaping and Fishers, and Coastal Survey Solutions throughout the project period.

---

## 1. **Project Background & Rationale**

**Current Data Limitations & Existing Surveys**

Stock assessments for many tropical marine reef fish species in the U.S. Caribbean (Puerto Rico and the U.S. Virgin Islands) are currently ranked as "data-poor" due to the absence of reliable, long-term catch-effort time series. This includes commercially and ecologically vital deepwater reef fishes such as queen snapper (*Etelis oculatus*) and silk snapper (*Lutjanus vivanus*), which are among the top landed finfish in the region and serve as indicator species for managing broader stock complexes.

Currently, NOAA SEFSC and its regional partners rely on two primary single-gear, fishery-independent surveys to generate size-structured abundance data across distinct depth zones:

<u>Puerto Rico Deepwater Reef Fish Survey ($50\text{-}450\text{ m}$) & Shallow Water Extension ($20\text{-}50\text{ m}$):</u>

- Modeled on the Hawaii Bottomfish Fishery-Independent Survey (BFISH), optimization of depth and substrate rugosity strata via Neyman allocation in 2023–2024 substantially reduced required sampling effort (from $n=535$ to $n=190$ for queen snapper; from $n=185$ to $n=89$ for silk snapper) and achieved coefficients of variation (CVs) of 13% for silk snapper and 23% for queen snapper. Power analyses indicate 10-15% CVs are achievable through refined vector ruggedness metrics (VRM) with further reductions in effort ($n=159$ and $n=84$, respectively).
- The primary survey gear for this project is currently vertical hook and line fishing. The survey conducts stratified random sampling throughout mapped mid to deepwater reef habitats (50 - 450 m) around Puerto Rico using the ‘standard fishing sample’ developed in the study by Richards et al. (2016), Ault et al. (2018a), and Overly and Smith (2026). 
- This project works collaboratively with commercial fishermen operating their own vessels with a local scientist (survey technician) onboard in Puerto Rico to generate CPUE, length composition, diversity indices, and distribution information for both exploited and non-target species using standardized hook and line fishing methods island-wide. The standard hook-line sample is 30 min of active fishing within a sample unit by one vessel using two lines fished simultaneously, each with 12 hooks and two bait types (i.e., squid and fish). 
- This project uses an optimized depth-rugosity stratification scheme paired with Neyman allocation of sampling effort among strata as determined in Smith et al. (in prep). The estimated sample size for acceptable CVs (<25%) for the hook and line CPUE data for both queen and silk snapper is 200 sample units (i.e, spatial map grid cells, 500 x 500 m). This equates to roughly 50 vessel days divided among participating commercial fishers (n=5 grids per day). Working relationships with the commercial fishing industry, built over the course of several years through prior projects, will allow for a quick start-up of the proposed work.
- Targeted snapper species are subsampled at sea. Subsampled specimens are retained for biological processing on land as part of a collaborative effort funded by the territorial initiative. Biological samples (otoliths, gonads, eyes, and tissue) are collected and archived for use in age, growth, reproduction, and population connectivity studies.
- Leveraged funds from the Cooperative Research Progran were secured to conduct sampling in shallow water to provide overlap between the NCRMP diver survey and the Puerto Rico Deepwater Reef Fish Survey. The sampling methodology is as described above for the Puerto Rico Deepwater Reef Fish Survey, but only within the depth interval of 20 - 50 m.

<u>National Coral Reef Monitoring Program (NCRMP) Reef Fish Visual (RFV) Survey ($0\text{-}30\text{ m}$):</u>

- Conducted biennially using a grid-based ($50 \times 50\text{ m}$) stratified random design allocated by hard-bottom habitat type, depth, and management zone.
- Stationary divers centered in a $15\text{ m}$ diameter circular plot conduct a 5-minute species rotation count (from the seafloor to vertical visibility limits), followed by abundance and length (min, mean, max) estimates using an all-purpose tool (APT) ruler/meter-stick reference to reduce magnification errors, alongside benthic substrate and relief metrics (averaging $15\text{-}20\text{ minutes}$ per sample).

**The Case for Optical Integration & Multi-Gear Calibration**

While the single-gear survey is performing well, multi-gear surveys that incorporate optical imagery have been well documented to further reduce CVs and sampling effort, and thus cost (Richards et al. 2016, Amin et al. 2017) and can begin to estimate absolute abundance for key taxa (Ault et al. 2018b). Implementing optical sampling in the Puerto Rico Deepwater Reef Fish Survey would allow for assistance on false negatives in the hook and line dataset—when fish are present but not taking hooks—as well as provide a way to detect sensitivity issues with other sampling gears utilized, and also gathering critical habitat information. The generation of stereo-video camera imagery is critical to collecting non-destructive species-specific, size-structured abundance and biomass data from both exploited and non-target species that are either not typically caught using traditional hook and line methods, restricted due to fishing regulations, or exhibit schooling behavior (Richards et al. 2016). In addition to species-specific, size-structured abundance, calibrated stereo-video cameras also provide precise localization (i.e. range and angle) of objects (i.e. fish and habitat features) within view (Williams et al. 2018). The generated range data from stereo-video camera systems has been used to model volumetric density as a function of range from the system, taking into account fish distance, camera sampling volume, and seafloor position (Williams et al. 2018). This specifically allows for the definition of a camera sampling unit (under ideal conditions), and the estimation of ‘q’ or the catchability coefficient, moving towards absolute abundance estimation, a “holy grail” for stock assessment (Ault et al. 2018b). This technology also allows for the ability to compare density with traditional generated count data from video.

Beyond these analytical advantages, integrating optical systems yields substantial operational, technological, and economic efficiencies. Collaborative research and development between SEFSC and the Pacific Islands Fisheries Science Center (PIFSC)—building on the Modular Optical Underwater Survey System (MOUSS)—has demonstrated that longer-wavelength LED lighting (amber and red-orange light, greater than 620 nm) appears to minimizes behavioral attraction and avoidance bias in deepwater reef fishes while extending optical sampling capabilities past the historical 220 m ambient light limit down to 450 m. Furthermore, quantitative intercalibration determines the relative fishing power across hook-and-line, diver counts, and cameras, enabling a habitat-stratified sampling design. Cost-benefit modeling demonstrates that shifting sampling in low-to-moderate complexity reef habitats (the majority of reef substrate) to drop cameras—while reserving divers and hook-and-line sampling for high-complexity reef habitats where camera views are obstructed—reduces total field survey costs by 63.2% (reducing total effort from 92 vessel days to 59 vessel days for 500 samples, theoretically) and frees dive teams to focus on other priority fishery species such as spiny lobster and queen conch. Finally, coupling this optical hardware with cloud-based artificial intelligence and machine learning pipelines (using VIAME for automated species detection, classification, and counting) significantly reduces manual video annotation labor and accelerates data delivery.

## Overall Goal & Core Objectives

To establish a cost-effective, standardized, multi-gear fishery-independent survey framework that generates accurate, precise, and timely size-structured abundance indices across the full depth range of U.S. Caribbean reef fishes ($0\text{--}450\text{ m}$), while reducing overall field effort, optimizing existing funding and personnel, and creating transferable hardware and analytical pipelines for traditionally underserved communities across the Caribbean and Pacific basins.

**Primary Research & Operational Objectives**

1. **Optical & Lighting Hardware Development, Refinement, and Field Testing (FY2027)**:
    - Develop, test, and replicate a compact, low-cost, lightweight, neutrally buoyant, back-to-back paired, underwater stereo-imaging system with wavelength-modified (amber and red-orange, $>620\text{ nm}$) LED lighting suitable for deployment off small commercial vessels across variable bathymetry ($0\text{-}450\text{ m}$).
    - Conduct domestic trials (Panama City, FL / Pascagoula, MS) followed by in-person deepwater trials with commercial fishers in Puerto Rico (Spring 2027) and paired multi-gear field comparisons (Summer 2027: Divers vs. Camera at $0\text{-}30\text{ m}$; Hook-and-Line vs. Camera at $20\text{-}450\text{ m}$) to validate buoyancy, retrieval mechanics, lighting attenuation, and stratum effects.
2. **AI/ML Image Library & Automated Video Pipeline Development (FY2027 – FY2028)**:
   - Establish final priority species list for US Caribbean with coordination across Caribbean Branch
    - Compile newly acquired FY2027–FY2028 imagery to build a labeled reference library of focal Caribbean managed reef fish species.
   - Adapt Gulf VIAME base models (refined via internal labeling and/or citizen science) and evaluate Caribbean-specific automated detection, and classification. 
4. **Comprehensive Multi-Gear Intercalibration Study (FY2028)**:
    - Execute a full-scale randomized block field experiment during Summer 2028 across shallow ($0\text{-}30\text{ m}$), mid-depth ($100\text{-}250\text{ m}$), and deep ($250\text{-}400\text{ m}$) habitats—including a $15\text{-}30\text{ m}$ overlap zone where all three gears are evaluated—to quantify relative fishing power ($q$), assess detection overlaps across methods, and establish conversion factors among diver counts, hook-and-line, and stereo-camera gears.
5. **Research-to-Operations (R2O) Transition & Regional Portability (FY2028+)**:
    - Satisfy SEFSC transition acceptance criteria (functional $0\text{-}450\text{ m}$ hardware metrics, AI/ML accuracy thresholds, intercalibration detection overlaps, and acceptable target species CVs) and deliver consolidated relational databases, trained field personnel, and final technical reports to NOAA SEFSC.
    - Ensure all hardware, defined camera sampling units, calibration metrics, and software pipelines are directly portable to neighboring U.S. Caribbean jurisdictions (USVI), South Florida, and Pacific Island surveys (PIFSC BFISH and Pacific NCRMP).

## 2. Project Timeline

## FY2027 (Project Year 1: October 1, 2026 – September 30, 2027\)

**Primary Objective (Activity 1):** Prototype hardware development, field testing, gear comparisons, and initiating the AI/ML image library.

### Phase 1: Hardware Development & Initial Testing (December 2026 – April 2027\)

* **Prototype Development & Domestic Testing (Oct – Dec 2026):**  
  * Develop compact, low-cost, underwater stereo-video camera systems and wavelength-modified LED lighting (amber and red orange wavelength (\> 620 nm)  light to minimize behavioral bias at depth).  (COMPLETED)
  * Ship prototype camera to Panama City (PC), FL, and conduct initial field trials in PC and Pascagoula (MS) to troubleshoot hardware. (IN PROGRESS)
  * Ryan C. constructs two additional camera systems prior to May 1, 2027\.  
* **Puerto Rico Hardware & Deepwater Testing (Jan 1 – Apr 30, 2027):**  
  * Ship prototype camera system to Puerto Rico on January 1, 2027\.  
  * Conduct in-person field trials with local commercial fishers in areas known for queen and silk snapper.  
  * Evaluate buoyancy, retrieval mechanisms, depth performance (up to 450 m), and wavelength-modified lighting attenuation and light timing before May 1st, 2027\.  
  * Port generated video imagery into the initial image library (led by Carly D. - Caribbean Fisheries branch) to begin training the VIAME AI/ML detection and classification pipeline.

### Phase 2: Multi-Gear Field Comparisons (Starting May 1 – September 30, 2027\)

* **Hook-and-Line & Camera Array Comparisons (HJR Reefscaping & Commercial Fishers):**  
  * **Start Date:** May 1, 2027 (piggybacking on the Puerto Rico Deepwater Reef Fish Survey \[50-450m\] and Shallow Water Extension \[20-50m\]).  
  * **Scope & Effort:** Concurrent camera and hook-and-line sampling across 20-450m depths over varied regions and substrate rugosities. Targets $\sim 5$ Primary Sample Units (PSUs, 500 x 500 m grids) per day across 24 field days (120 total PSUs)  
  * **Protocol:** Deploy stereo-cameras (2–3 drops per grid for 20 minutes total bottom time), retrieve cameras, and immediately conduct <!-- gdoc_comment_begin: c1 -->standardized 30-minute two-line hook-and-line fishing in the same grid.<!-- gdoc_comment_end: c1 --> Exploratory PSU locations are pre-selected based on survey sites selected for 2027\.&nbsp;  
  * ****Additional Details/Notes:**&nbsp;**The video component is to be conducted alongside the standard hook and line sampling so that dataset remains fully intact.   
* **Diver & Camera Array Comparisons (NCRMP RFV):**  
  * **Start Date:** May 1, 2027\.  
  * **Scope & Effort:** Concurrent sampling in shallow reef habitats (0-30 m) within 50x50m NCRMP grids.  
  * **Protocol:** Deploy the camera array at the center of the 15m diameter circular diver plot to record simultaneously during the stationary diver’s 5-minute species count and subsequent size/habitat measurements.

---

## FY2028 (Project Year 2: October 1, 2027 – September 30, 2028\)

**Primary Objective (Activity 2):** Data analysis, algorithm refinement, and executing the full-scale randomized block gear intercalibration study.

### Phase 3: Data Analysis & Experimental Refinement (Fall 2027 – Spring 2028\)

* **Analyze Summer 2027 Comparison Data:** Process and evaluate FY2027 gear comparison data (Diver vs. Camera, Camera vs. Hook-and-Line) to refine camera-lighting hardware and finalize sampling protocols.  
* **AI/ML Pipeline Advancement:** Incorporate FY2027 video data into the VIAME software pipelines, using Gulf base models corrected via internal labeling to build a Caribbean-specific algorithm.  
* **Site Selection:** Analysts generate randomized PSU and dive locations for the upcoming summer calibration experiments.

### Phase 4: Full Gear Calibration Study (May – September 2028\)

A comprehensive randomized block field study across 0-450m to quantify relative fishing power ($q$) and standardize abundance-at-size indices across all three gears:

The following Table represents an estimate of sampling method and effort, but subject to change based on previous data analysis.
&nbsp;

| Gear / Team | Depth Range | Region & Grid Size | Sampling Effort & Schedule | Operational Details |
| :---- | :---- | :---- | :---- | :---- |
| **Divers & Camera**  | 0-15m | **East Coast Puerto Rico**      (50x50 m NCRMP Grids) | **8 field day**                                     6 dives/day $\times$ 4 divers \= 24 dives/day **(192 total dives)** | 3 CSS divers \+ 1 CIMAS diver daily. Standard NCRMP circular plot protocol with simultaneous central camera deployment. |
| **Divers & Camera** | 15-30m | **Southwestern Puerto Rico** (50x50 m NCRMP grids) | **8 field days**                                             6 dives/day $\times$ 4 divers \= 24 dives/day **(192 total dives)** | 3 HJR divers \+ 1 CIMAS diver daily. Standard NCRMP circular plot protocol with simultaneous central camera deployment. |
| **Hook-and-Line & Camera** (2 commercial vessels) | 15-30m (Shallow) | **Puerto Rico Reef Habitats** (500 x 500 m PSUs) | **12 vessel days**                             (6 days $\times$ 2 vessels)  6 PSUs/day per vessel   **(72 total PSU samples)** | 6 randomized PSUs sampled 6 times each by 2 commercial vessels. Overlaps with the 15 \- 30 m diver depth zone to link all three gears. |
| **Hook-and-Line & Camera** (2 commercial vessels) | 100-250m (Mid-Depth) | **Puerto Rico Reef Habitats** (500 x 500 m PSUs) | **13 vessel days** (6–7 days $\times$ 2 vessels) 5–6 PSUs/day per vessel  **(72 total PSU samples)** | 6 randomized PSUs sampled 6 times each by 2 commercial vessels using concurrent camera drops and standardized hook-and-line sets. |
| **Hook-and-Line & Camera** (2 commercial vessels) | 250-450m (Deep) | **Puerto Rico Reef Habitat** (500 x 500 m PSUs) | **13 vessel days** (6–7 days $\times$ 2 vessels)  5–6 PSUs/day per vessel  **(72 total PSU samples)** | 6 randomized PSUs sampled 6 times each by 2 commercial vessels using concurrent camera drops and standardized hook-and-line sets. |

### Phase 5: Project Wrap-up and Operational Transition (Sept 30th, 2028\)&nbsp;

* **Final Deliverables:** Deliver consolidated sampling databases, calibrated AI/ML Caribbean reef fish algorithms, and the final technical report to NOAA SEFSC.  
* **Transition to Operations:** Evaluate project outcomes against transition gates to launch the operational multi-gear US Caribbean survey.

---
author: Katherine Overly - NOAA Affiliate
---
