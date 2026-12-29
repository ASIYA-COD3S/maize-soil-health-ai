# maize-soil-health-ai
Multimodal AI soil health and maize nutrient deficiency diagnostic platform for smallholder farmers in Kenya.
Research & System Architecture Document
Project Title: Multimodal AI Soil Health & Crop Diagnostic Platform (Pilot Case: Maize in Kenya)
Stage: Research & Data Audit Milestone
Anchor Region: Kisii County, Kenya

1. Problem Statement & Market Gap
Beginner and smallholder maize farmers in Kenya face severe yield losses caused by unaddressed soil conditions particularly soil acidity, nutrient lockup, and poor drainage that manifest visibly as leaf discoloration and stunted growth. While mobile soil-testing vans and handheld spectrometer services exist across East Africa, they remain constrained by scheduled ward visits, hardware availability, out-of-pocket testing fees, and a lack of follow-up guidance on how to execute multi-week soil recovery procedures.
This project bridges that gap by combining zero-hardware smartphone image analysis (soil surface + crop leaves) with 30-meter geospatial soil chemistry to deliver:
Instant, offline-capable pre-diagnosis in the field.
Plain-language, step-by-step soil and crop recovery schedules grounded in Kenyan agronomy standards.
Automated diagnostic packaging and online triage to specialized Soil Doctors when severe or mid-season unrecoverable conditions are detected.

2. Geospatial Proof-of-Concept (Kisii County Benchmark)
During the research phase, a live query of the iSDAsoil 30m Cloud-Optimized GeoTIFF catalog was executed for sample farm coordinates in Kisii (Latitude: -0.6817, Longitude: 34.7667, topsoil 0–20 cm):
Soil pH: 5.50 (Borderline strong soil acidity; risks aluminum toxicity and phosphorus fixation)
Extractable Phosphorus (P): 6.39 ppm (Critically deficient compared to the 15–20 ppm baseline required for healthy maize)
Total Nitrogen (N): 2.00 g/kg (Moderate organic nitrogen; requires timed top-dressing)
Extractable Potassium (K): 147.41 ppm (Adequate baseline levels)
Key Takeaway: Recommending standard acidifying fertilizers (such as DAP) based solely on crop type without accounting for Kisii's 5.50 pH and 6.39 ppm phosphorus lockup wastes farmer capital. Combining GPS soil baselines with visual leaf confirmation prevents misdiagnosis.

3. Agronomic Decision Engine & Soil Doctor Escalation Matrix
Diagnostic rules, lime/fertilizer application rates, and specialist escalation triggers were synthesized from four authoritative manuals:
KCEP Maize Extension and Training Manual (KALRO & Ministry of Agriculture)
Soil Acidity and Liming Handbook for Kenya (KALRO & Gatsby Africa)
FAO Visual Soil Assessment: Maize Field Guide
Farm Africa Maize Production Training Manual
Maize Diagnostic & Agronomic Escalation Decision Table
Soil Condition & pH / Physical Constraints
Matching Leaf, Root & Soil Symptoms
Step-by-Step Farmer Recovery Procedure (Timing, Application Rates & Warnings)
Escalation Triggers to Online Soil Doctor / Specialist
Soil Acidity & Aluminium (Al3+) / Hydrogen (H+) Toxicity (pH < 5.5; extremely acidic at pH < 4.5)
• Roots are swollen, stunted, and crooked with very few fine lateral roots.
• Direct root tip death occurs at pH < 4.5.
• Severe overall plant growth stunting and restricted water/nutrient uptake.
1. Timing: Apply agricultural lime 4–6 weeks before planting under moist soil conditions.
2. Rates: Broadcast 2.0 to 4.0 t/ha (0.8–1.6 t/acre) of ground limestone/dolomite, or micro-dose at ~2.0 t/ha into planting holes. Incorporate into topsoil (20–30 cm).
3. Organic Matter: Apply compost/manure 2 weeks before planting to bind toxic free aluminium.
4. Warnings: Avoid spreading during high winds; do not over-lime (pH > 6.5) as it locks up micronutrients; avoid acidifying fertilizers like DAP or Urea.
• Severe root stunting discovered mid-season in a standing crop (surface lime cannot reach subsoil or react mid-season).
• Suspected Aluminium Saturation > 30% (critical threshold where maize yields collapse).
• Soil pH < 4.5 requiring laboratory buffer pH testing (SMP).
Phosphorus (P) Deficiency & Fixation (Triggered by acidic soils pH < 5.5 or alkaline soils pH > 7.5)
• Older/lower leaves turn reddish-purple along leaf margins and tips.
• Stunted early seedling vigor, thin stems, and delayed maturity.
1. Pre-Planting Correction: Correct soil acidity first (pH < 5.5) using agricultural lime 4–6 weeks prior to planting so phosphorus becomes chemically available.
2. Basal Application: Apply phosphorus-rich basal fertilizer (such as TSP or Mavuno Planting) in planting furrows/holes at planting time, covered lightly with soil before placing seed.
3. Organic Integration: Mix well-decomposed farmyard manure (4–8 t/ha) into planting holes to improve P availability.
• Persistent purple leaf discoloration despite recent basal phosphorus application (indicates severe soil P-fixation or root damage).
• Combined symptoms of severe stunting and suspected multi-nutrient lockup.
Nitrogen (N) Deficiency (Leached sandy/high-rainfall soils or exhausted topsoil)
• V-shaped yellowing (chlorosis) starting at the tip of older, lower leaves and progressing down the midrib.
• Upper/younger leaves remain pale green; spindly stalks and small ears.
1. Timing: Split top-dressing into two applications—first when maize is knee-high (45–60 cm / 3–4 weeks after emergence) and second just before tasseling.
2. Fertilizer Choice: Use non-acidifying Calcium Ammonium Nitrate (CAN) at 50–100 kg/acre (or split 1 bag/acre per application) in acidic zones (pH < 5.5) instead of Urea.
3. Placement: Apply in a ring 5–10 cm away from the stem when soil is moist, and cover lightly with soil.
4. Warnings: Never apply CAN onto dry soil or directly onto wet leaves (causes leaf scorch).
• Widespread yellowing across the entire field within days of heavy rain (requires tailored split-dose leaching recovery plan).
• Yellowing accompanied by leaf mottling/striping (must rule out Maize Streak Virus vs. nitrogen deficiency).
Potassium (K) Deficiency (Exhausted continuously cropped soils)
• Brown, scorched-looking leaf margins ("firing") starting at the tips and edges of older lower leaves.
• Weak stalks prone to lodging (falling over) and poorly filled grain tips.
1. Basal / Top-Dress Application: Apply potassium-containing blends such as NPK 17:17:17 at planting or Muriate of Potash (MOP) based on soil test deficits.
2. Crop Residue Management: Retain and incorporate maize stover/residues after harvesting rather than burning, as stover holds high potassium reserves.
3. Organic Matter: Incorporate compost or well-cured farmyard manure during land preparation.
• Severe late-vegetative lodging combined with marginal leaf scorching across multiple plots requiring custom NPK ratio formulation.
Waterlogging, Soil Compaction & Iron (Fe) / Manganese (Mn) Toxicity (Heavy clay, hardpan, or poorly drained soils)
• Necrotic brown spots on older leaves and chlorotic foliage.
• "Bronzing" of leaves, starting as tiny brown spots on older leaves spreading from tip to base under flooded conditions.
• Shallow horizontal ("pancake") root growth unable to penetrate hardpan.
1. Timing: Install field drainage channels before land preparation.
2. Remediation: Apply pre-season organic matter and lime to precipitate soluble Mn and Fe into non-toxic solids.
3. Warnings: Do not top-dress standing waterlogged crops; applied nutrients will not be absorbed under anaerobic conditions.
• Persistent leaf bronzing and necrosis in low-lying, poorly drained fields requiring professional site drainage assessment and soil nutrient toxicity testing.
• Subsoil hardpan compaction identified mid-season requiring deep-ripping/subsoiling plans for the next cycle.

Maize Diagnostic & Agronomic Escalation Decision Table

Key Summary of Escalation Protocols
Mid-Season Limitations: If severe root stunting (Al toxicity) or subsoil hardpan compaction is identified mid-season, standard field steps cannot fix the standing crop. The farmer must be escalated to a soil specialist to design a pre-season liming and deep-ripping plan for the next cycle.
Data Package for the Soil Doctor: Before consulting an online soil doctor, the platform automatically packages:
Geospatial & Lab Data: iSDAsoil baseline chemistry (pH, N, P, K, soil texture) plus any lab results (pH in H2O and 1N KCl, exchangeable Al3+,Ca2+,Mg2+,K+, and calculated Aluminium Saturation %).
Visual Evidence: Smartphone photos of the soil surface, close-up maize leaves, and excavated root architecture (stubby vs. horizontal growth) alongside field symptom distribution.
Agronomic Logs: History of applied fertilizers (e.g., DAP vs. CAN), lime history, crop growth stage, and tillage depth.

4. Dataset Audit & Preprocessing Strategy
A. Geospatial Soil Chemistry Layer (iSDAsoil)
Source: iSDAsoil Open Geospatial Dataset (30m spatial resolution, 0–20 cm depth).
Features: pH, Nitrogen, Phosphorus, Potassium, Clay %, Sand %, Silt %.
Integration Strategy: Query via single-point API or cached regional tiles using the farmer's device GPS coordinates.
B. Maize Leaf Nutrient Deficiency Dataset (Kaggle)
Source: Maize Plant Leaf Nutrient Deficiency Dataset (17,600 labeled .jpg images).
Classes: NAB (Nitrogen Absent: 1,535), PAB (Phosphorus Absent: 5,346), KAB (Potassium Absent: 4,301), ZNAB (Zinc Absent: 2,545), ALL Present (Healthy: 1,470), ALLAB (All Absent: 2,430).
Audit Findings & Mitigations:

