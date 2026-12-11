# Photocatalytic Shadowgram Tier Sheets for Edge-Read Counting of Wrapped Pallet Interiors

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Manufacturing & Robotics](https://unpatentable.org/innovation/?domain=manufacturing-robotics)
**Subdomain:** [Supply Chain Integration](https://unpatentable.org/innovation/?domain=manufacturing-robotics&subdomain=supply-chain-integration)

---

### Why We Invented This Technology
Every time a pallet arrives at a warehouse, store backroom, clinic storeroom or factory dock, someone has to confirm the case count against the paperwork. The inner cases of a stacked, stretch-wrapped pallet are hidden, so receivers either count the visible faces and multiply (wrong when layers are short, mixed or hollow-stacked), or cut the wrap and restack by hand. This affects tens of millions of receiving clerks, stockroom workers and drivers waiting for a signature worldwide, costing roughly 1-5 minutes per pallet across what is plausibly billions of pallet receipts a year (my estimate, not a searched figure). If nothing changes, miscounts keep feeding shortage claims, phantom inventory, empty shelves, driver detention at docks and avoidable lifting strain.

### The Innovation
## Abstract
Stretch-wrapped pallets hide their interior cases from every optical counter. This concept inverts the task: the cases count themselves at the only moment each one is exposed, during stacking. A transparent tier sheet under every layer carries a UV-only photocatalytic indicator coating (anatase TiO2, resazurin, formate donor). A brief UVA flash after each layer is placed converts the dye to fluorescent resorufin only where no case shadows the sheet. The sheet then acts as a planar waveguide. At receiving, visible light launched into its edge through the wrap excites the hidden record, and a filtered camera reads the edge glow. Uncovered area divided by case footprint yields the interior count without unwrapping.

## Background & Prior Work
Receiving-dock vision systems count visible faces and extrapolate the interior from the stacking pattern (Vimaan PalletSCAN; Roboflow's palletizing guidance limits cameras to exposed faces and recommends build-time tallies). Related patent filings (WO2026044225A1) count per layer by camera during assembly. Case-level RAIN RFID reaches interior cases but needs a tag on every case, and vendors note that reads near liquids or metal depend on site tuning. Check-weighing is limited by pallet tare and case-weight variation. Depalletizer patents (US7481472B2) detect missing cases with light beams only after a layer is lifted.

Separately, Mills and co-workers developed resazurin photocatalyst activity indicator inks to grade self-cleaning coatings. Luminescent solar concentrators established edge collection of fluorescence trapped in sheets. No retrieved source uses the load as a photomask, or a tier sheet as a latent-image waveguide read from its edge.

## Competitive Landscape & Strategic Edge
Vision vendors (Vimaan, Zebra, Cognex-based integrators) compete on inference quality, but inference cannot see a bridged interior void. RFID vendors compete on read rate, with tag cost recurring on every case. X-ray and millimetre-wave imaging are capital-heavy and were absent from the retrieved receiving-dock results. The blind spot is the tier sheet. It is already inserted between layers in beverage, can and glass supply chains and already pooled and washed, yet it is treated as inert packaging. Making the separator the record carrier requires no per-case consumable and no data link between trading partners. The evidence travels inside the load and is read by the receiver's own instrument. Reading is standoff and non-contact.

## Core Concept
**Inversions.** Three assumptions are reversed.
1. Counting moves from receipt to stacking, as a physical by-product of the build.
2. Light cannot reach the interior, so the interior is recorded before it becomes interior, with the cases as their own photomask.
3. The receiver interrogates the separators' edges rather than the cases.

**Sheet construction.**
- **Core:** amorphous PET sheet without UV absorber, 0.8–1.0 mm thick, n≈1.57, sized to the load plus a 5–8 mm lip.
- **Bottom face:** permanent acrylic cladding at least 3 µm thick (n≈1.49), so case tops below do not frustrate guiding.
- **Top face:** a washable 3–6 µm dry coating that serves as both indicator and cladding. It contains:
  - hydroxyethyl cellulose binder (n≈1.48–1.50);
  - resazurin at 0.2–1 mM in the dry film;
  - colloidal anatase, 10–25 nm, at 1–5 wt%;
  - glycerol at 10–20 wt% as humectant;
  - sodium or potassium formate at 5–15 wt% as hole scavenger.
- **Edge faces:** a lacquer that blocks wavelengths below 400 nm and passes visible light, so guided daylight UVA cannot fog the interior.
- **Lip:** the same coating with roughly 30-fold less anatase, forming a desensitised witness zone.

**Photochemistry.** UVA absorbed by anatase generates electron–hole pairs. Electrons reduce blue, weakly fluorescent resazurin irreversibly to pink, strongly fluorescent resorufin; oxygen does not reverse this step. Holes oxidise the donor. The cross-domain element comes from carbon capture and utilisation, where photocatalysts reduce CO2 through the CO2•− radical to formate. Here that pathway runs backwards. Formate, a CO2-utilisation product, is photo-oxidised to CO2•−, a strong reductant that can deliver a second reducing equivalent per photon (the current-doubling effect known for formate on TiO2). This is expected to lower the write dose. The glycerol-only Mills formulation is the fallback embodiment.

**Write step.** After layer k+1 is complete and before the next sheet is placed, a 365–385 nm LED bar on the sheet-inserter gantry, or a guarded flood, delivers an estimated 30–100 mJ/cm² at sheet level.
- *Dose basis (estimate):* 30 mJ/cm² at 365 nm is about 5.5×10^16 photons/cm². With roughly 14% absorbed by the anatase, converting about 10^14 dye molecules/cm² requires a quantum efficiency near 3%. The true dose must be measured.
- *Dose ceiling:* resorufin can be over-reduced to non-fluorescent dihydroresorufin, reported to lag the first step by only about fourfold on anatase. Dose is therefore capped at about three times the conversion dose.
- *Masking:* cases shadow their footprints. Narrow inter-case gaps (millimetres wide, 200–300 mm deep) admit negligible light. Any missing case leaves a fully exposed footprint.
- *Witness code:* the lamp projects a stripe pattern of about 8 mm period onto the lip at an estimated 1 J/cm².
- *Ambient blindness:* TiO2 does not absorb above about 390 nm, so LED warehouse lighting and the visible read light do not write.

**Read step.** At a dock-door portal, cameras first locate the sheet edges. Projectors then place modulated lines of two visible wavelengths on each edge: λ1≈532 nm, favouring resorufin absorption, and λ2≈620 nm, favouring resazurin.
- *Guiding:* light entering an edge of a sheet with n greater than √2 is trapped. Rays within about ±10° of the sheet plane internally strike the faces at 80° or more, above the core/binder critical angle of about 71°.
- *Evanescent sampling:* a ray in a 1 mm sheet makes about 88 top-face reflections per metre. Each samples an effective evanescent thickness of roughly 0.3–0.6 µm (Harrick estimate). Total absorbance is about 0.01–0.05 per metre, which is optically thin, so the signal is near-linear in exposed area.
- *Collection:* resorufin emission in the evanescent zone couples partly back into guided modes and exits the edges. Global-shutter cameras with 650 nm long-pass filters and synchronous on/off frame differencing isolate the edge lines from ambient light and cardboard autofluorescence.
- *Signal (estimate):* about 0.1 µW of edge emission per case-sized void per milliwatt coupled.

**Count algorithm.**
1. Exterior vision gives each layer's hull width W_k and depth D_k, the case footprint A_case, and the visible gap allowance γ (0–3%).
2. The ratio S(λ1)/S(λ2), summed over two opposite faces, maps through a commissioning calibration to the exposed fraction f_k. Coupling efficiency, wrap scatter and camera distance cancel in the ratio.
3. N_k = round[W_k·D_k·(1 − f_k) / (A_case·(1+γ))], and N = ΣN_k.
4. The result is integer-valid when T_k·(δf+δγ) is below 0.5, where T_k is the nominal cases per layer.
5. Lip stripe modulation above threshold marks the sheet "valid". A missing or fogged witness returns "invalid" and routes the pallet to manual count.

A sheet that was never flashed therefore cannot be read as a full layer. Alternative λ2 channel: guided 620 nm attenuation measured at the opposite edge.

## Physics & Logical Feasibility
Every element rests on established behaviour:
- band-gap excitation of anatase below about 390 nm;
- irreversible resazurin-to-resorufin reduction in Mills-type inks;
- total internal reflection and evanescent absorption;
- edge collection of trapped fluorescence, as in luminescent concentrators.

Scattering by 10–25 nm anatase in the low-field cladding is estimated at a few percent per metre. Energy demand is modest: 10 mW/cm² over 1.2 m² is about 120 W of optical UVA for three seconds, delivered inside existing palletizer guarding.

Critical assumptions needing measurement:
- guided loss of commercial APET at 532–650 nm below about 3 dB/m;
- dark stability of unexposed resazurin with formate over weeks at 5–40 °C;
- re-oxidation of dihydroresorufin in air;
- cases opaque to UVA (clear shrink-wrapped bottle trays would read as voids);
- resazurin fluorescence contrast sufficient for the ratio, with more than fivefold reported.

## Implementation Readiness & Key Constraints
- **Months 0–6:** coupon studies of dose–response, fluorescence contrast, humidity and temperature stability, formate versus glycerol, and slab-waveguide loss.
- **Months 6–12:** full-size sheets coated by slot-die or gravure; bench reader with a 532/620 nm line projector and two filtered cameras; calibration of f_k against staged voids.
- **Months 12–24:** pilot on a closed-loop lane with pooled layer pads; integration of the LED bar with a sheet inserter; wash-and-recoat qualification.

Constraints:
- a sheet is required under every layer;
- unused sheets must be stored in UV-opaque magazines;
- the UVA source needs eye and skin interlocks;
- the water-soluble topcoat is vulnerable to condensation in cold chains (crosslinked PVA with alkaline stripping is the alternative);
- scratched cladding raises guided loss.

All components (UVA LEDs, industrial cameras, APET sheet, commodity dyes) are commercially mature.

## Utility & Purpose
The system removes the manual interior count at receiving. A forklift pass through the portal returns a per-layer case count, the location of any short layer, and an explicit valid or invalid flag. Exceptions go to targeted audit instead of every pallet being opened. Beneficiaries include retailers' and wholesalers' receiving docks, third-party logistics operators, and shippers facing shortage claims, who gain physical evidence of what was stacked. Immediate use cases are single-SKU pallets of opaque corrugated cases in grocery, beverage, household goods and pharmaceuticals, where tier sheets are already common or cheap to add.

## Potential Applications & Impact
Beyond receiving, the same sheets give palletizer operators in-line confirmation of layer completeness. They also give auditors and customs a non-intrusive completeness check, and give insurers evidence bound to the load. Mixed-SKU pallets could be handled when case footprints differ, using two-face profiles to localise voids.

More broadly, the concept treats packaging separators as write-once optical memory addressed through their edges. That could extend to recording tilt, wetting or thermal excursions with other indicator chemistries. It also shows a non-analytical use for photocatalyst indicator inks and an image-writing role for formate photochemistry. The CO2 quantities involved are trivial; the carbon-capture link is mechanistic, not climatic. Open publication keeps separator-as-sensor designs available to pallet poolers and small shippers.

## Market/Adoption Feasibility (If Applicable)
All cost figures are estimates. A 1 mm APET sheet for a 1.0×1.2 m pallet weighs about 1.6 kg, costing a few dollars and amortised over tens of trips in existing pad-pooling loops. Coating consumables are cents per cycle. A portal with projectors and two cameras should cost on the order of a mid-range vision station. The main barrier is two-sided adoption: shippers must add the flash step for receivers to benefit. Retailer compliance programmes and pallet poolers are the natural drivers. The enablers are already in place: tier-sheet inserters, pad-washing infrastructure, inexpensive high-power UVA LEDs and dock-door vision portals.

## Risk & Counterarguments
- **Build-time record:** the record reflects the build, not later tampering. However, an interior case cannot be removed without unstacking, and wrap integrity covers the rest.
- **Deliberate fraud:** a shipper could mask sheets on purpose. The system targets honest miscounts.
- **Radiometric accuracy:** a void far from both read faces is weighted roughly 10% lower (estimate). This limits integer resolution to a few missing cases per layer; larger shortages are reported as estimates.
- **Daylight fogging:** fogging of the lip forces manual fallback, which is fail-safe but costs time.
- **Simpler alternative:** build-time cameras can capture the same information digitally. The advantage here is evidence that needs no shared IT.
- **Chemistry:** formate could raise dark reduction, and dye-sensitised writing by read light must be excluded.
- **Regulatory:** UVA exposure limits apply at the palletizer.

## Open Questions & Future Research Directions
- What write-dose window separates full resazurin conversion from over-reduction in formate-containing films?
- How long does the latent image persist across humidity and temperature cycles?
- Does resazurin's weak fluorescence support the ratio, or is the transmission reference better?
- Can limited-angle reconstruction from two faces localise voids for mixed-SKU loads?
- Would extruded dye-free cores with laminated, peelable indicator films simplify reuse?
- Can visible-light photocatalysts paired with a narrow-band write source remove the UVA safety burden without admitting ambient fogging?
- Could a reversible dye sealed behind an oxygen barrier make the sheets rewritable?
- Can standards bodies define a common witness code and read geometry?

## Novelty Threshold Justification
**Medium Novelty**: a cross-domain synthesis whose central mechanism was not found in prior art. The closest art falls into three groups.
- Mills-type resazurin inks ([ACS review](https://pubs.acs.org/doi/10.1021/accountsmr.1c00196)) are used to grade photocatalytic surfaces, not to record object occupancy.
- Vision counters ([Vimaan](https://vimaan.ai/inventory-tracking-products/pallet-scan-systems/)) extrapolate the interior.
- [US7481472B2](https://patents.google.com/patent/US7481472B2/en) detects missing cases by beam after de-layering.

New here are:
1. the load acting as a photomask that writes a per-layer occupancy latent image into a photocatalytic tier sheet;
2. the same sheet serving as an evanescently read waveguide interrogated through the wrap;
3. a desensitised stripe-coded witness that makes failures fail-safe;
4. formate/CO2•− reverse-CCU chemistry as the write amplifier.

## References & Prior Art Checks
From recall (no URL retrieved):
- Weber & Lambe, luminescent solar concentrators, Applied Optics, 1976.
- Han, frustrated-total-internal-reflection multi-touch sensing, UIST 2005.
- GS1 EPC Gen2 (RAIN RFID) standard.
- Harrick, Internal Reflection Spectroscopy, 1967.
- Current doubling by formate on TiO2 (general photoelectrochemistry literature).

**Prior art searched:**
1. Query: "pallet tier sheet OR "slip sheet" OR "layer pad" sensor detect missing case interior void count cases per layer light guide patent"
   - [US7481472B2](https://patents.google.com/patent/US7481472B2/en)
   - [WO2026044225A1](https://patents.google.com/patent/WO2026044225A1/en)
   - [US11845620B2](https://patents.google.com/patent/US11845620B2/en)
   - [US20020002937A1](https://patents.google.com/patent/US20020002937)
2. Query: "count cases on stretch-wrapped pallet without unwrapping hidden interior cases millimeter wave OR X-ray OR RFID OR vision pallet case count verification receiving"
   - [Vimaan PalletSCAN](https://vimaan.ai/inventory-tracking-products/pallet-scan-systems/)
   - [Roboflow palletizing](https://roboflow.com/ai/palletizing)
   - [Senitron RFID](https://senitron.net/rfid-inventory-management-system/)
   - [Seuic RFID](https://www.seuic.com/en/news-product/rfid-tracking-for-warehouse-assets-achieving-real-time-visibility-for-pallets-and-containers.html)
3. Query: "resazurin TiO2 photocatalyst indicator ink shadow mask latent image fluorescence resorufin planar waveguide edge readout occupancy record"
   - [Mills paii review](https://pubs.acs.org/doi/10.1021/accountsmr.1c00196)
   - [An intelligence ink for photocatalytic films](https://www.researchgate.net/publication/7823683_An_intelligence_ink_for_photocatalytic_films)
   - [Photocatalyst activity indicating adhesive labels](https://pureadmin.qub.ac.uk/ws/files/139710571/JPHOTOCHEM_2017_1414.pdf)
   - [Modified resazurin ink testing](https://www.researchgate.net/publication/389984548_Modified_Resazurin_Ink_Testing_and_the_Fluorescence_Probe_Method_for_Simple_and_Rapid_Photocatalytic_Performance_Evaluation)

No search returned the combined mechanism. Only result summaries were reviewed, not full patent texts.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/photocatalytic-shadowgram-tier-sheets-for-edge-read-counting-of-wrapped-pallet-interiors)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-photocatalytic-shadowgram-tier-sheets-for-edge-read-counting-of-wrapped-pallet-interiors)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-photocatalytic-shadowgram-tier-sheets-for-edge-read-counting-of-wrapped-pallet-interiors)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Photocatalytic-Shadowgram-Tier-Sheets-for-Edge-Read-Counting-of-Wrapped-Pallet-Interiors.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Photocatalytic-Shadowgram-Tier-Sheets-for-Edge-Read-Counting-of-Wrappe.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Photocatalytic-Shadowgram-Tier-Sheets-for-Edge-Read-Counting-of-Wrap.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/RVe97u0rnaiKbEMKrEB1UfUBy8CcWCcTX4YTnTlgWI8)
- [View Implementation Guide on Arweave](https://arweave.net/iLJsLwU4d_Zb6Zd53f8p9SaCX9URwuF0ul6SvMjadN8)

**Suggested Citation:**
> Unpatentable.org (2026). *Photocatalytic Shadowgram Tier Sheets for Edge-Read Counting of Wrapped Pallet Interiors.* Defensive Publication Series.
> https://unpatentable.org/innovation/photocatalytic-shadowgram-tier-sheets-for-edge-read-counting-of-wrapped-pallet-interiors

---

```json
{
  "domain": "Manufacturing & Robotics",
  "subdomain": "Supply Chain Integration",
  "published": "2026-12-11",
  "arweave_main_tx": "RVe97u0rnaiKbEMKrEB1UfUBy8CcWCcTX4YTnTlgWI8",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "iLJsLwU4d_Zb6Zd53f8p9SaCX9URwuF0ul6SvMjadN8",
  "value_unlocked": "$24B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
