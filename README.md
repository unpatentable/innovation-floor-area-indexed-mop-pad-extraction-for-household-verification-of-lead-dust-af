# Floor-Area-Indexed Mop Pad Extraction for Household Verification of Lead Dust After Wildfire

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Disaster Response](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=disaster-response)

---

### Why We Invented This Technology
WHO IS HURT: Families returning to homes that survived an urban wildfire can face lead-bearing dust they cannot see, and toddlers who crawl and put their hands in their mouths are most at risk because lead can permanently harm brain development. California has logged over 13,000 smoke-damage claims, a rough guide to the households affected rather than a count of contaminated homes. In a November 2025 residents' survey of about 50 Eaton Fire homes, most of them professionally cleaned, [63% still had elevated lead](https://laist.com/news/housing-homelessness/altadena-eaton-fire-homes-post-remediation-testing-lead-asbestos); the sample is small and self-selected, so this is a warning sign, not a prevalence rate. If nothing changes, some families will live with avoidable lead exposure while others stay displaced or pay for repeat cleaning without knowing if it worked. The harm is mostly chronic and the number of homes is modest, but it recurs with each fire that burns older neighbourhoods. WHY NOW: A UCLA-led study in Environmental Science & Technology Letters (January 2026) found that [some indoor VOCs peaked after the 2025 Los Angeles fires were out](https://pubs.acs.org/doi/10.1021/acs.estlett.5c00919), especially in unoccupied homes, consistent with off-gassing from indoor materials. A related 2026 paper in the same journal found that [indoor surfaces kept emitting VOCs after the fires](https://pdxscholar.library.pdx.edu/cgi/viewcontent.cgi?article=1548&context=mengin_fac), and separate sampling of 19 homes before reoccupation [found some lead results above an EPA benchmark](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC12797226/). The VOC findings do not show that lead behaves the same way, but together these studies show that a home cannot be assumed clean once the smoke clears. California's AB 1642, signed in September 2026, reportedly sets interim lead clearance for wildfire-zone homes using federal dust-lead action levels, [listed as 5 micrograms per square foot for floors](https://thelaglobe.com/smoke-damage-bills-newsom-deadline), which gives a household check a concrete target. ALREADY SOLVED? The best current options are laboratory dust wipes and an independent hygienist, which [one homeowner said cost a few thousand dollars](https://www.aol.com/articles/home-survived-los-angeles-fires-110005000.html). These measure only the spots sampled on that day, so they do not show whether dust later returns from ducts, attics, wall gaps or soft furnishings. California's new rules should help with insured testing, but they cover [claims arising from January 1, 2027](https://restorationintel.com/california-smoke-clearance-file-ab-1642-ab-1795/), so earlier fires may fall outside the claims provisions, and renters, uninsured families and people elsewhere may still be left out. My searches found no affordable household check validated at this limit, but they did not cover mail-in wipe prices or DIY kit accuracy, so that gap should be confirmed.

### The Innovation
## Abstract
This method turns the last cleaning pass over a floor into the lead test. One damp pad wipes a measured zone, then soaks in a volume of citric acid proportional to that zone's area. A fixed dilution makes an ordinary 15 ppb drinking-water lead strip trip at the same lead removed per square foot, whatever the room size. A mass balance converts "lead removed" into an upper bound on lead remaining. Repeating the pass measures how fast dust returns from hidden places, and a simple rule sets the next cleaning date. The approach reverses the usual assumption that testing follows cleaning and needs a small sample and a sensitive instrument. It is a screening method and still requires laboratory validation.

## Background & Prior Work
Laboratory dust wipes normally sample about 1 ft² and give no immediate answer. NIOSH 9105 rhodizonate wipes respond at roughly [5–15 µg per sample](https://www.cdc.gov/niosh/docs/2003-154/pdfs/9105.pdf), and dirt can mask the color. Perovskite sprays have a reported dust limit near [93 µg/ft²](https://pubs.rsc.org/en/content/articlehtml/2026/ay/d5ay01275a). An [NCHH study](https://nchh.org/resource-library/Electrostatic_Cloth_and_Wet_Cloths_Field_Study_in_Residential_Housing_Final_Report.pdf) already proposed that one cloth used across a whole floor concentrates dust, but it judged visible soiling, not lead.

**Incumbent and margin:** Against one mailed laboratory wipe, this method should be about five times likelier to catch a 5 ft² hot patch in a 25 ft² crawl zone.

**Basis:** One randomly placed 1 ft² wipe hits the patch 5/25 = 20% of the time; the pad crosses all 25 ft² and, at design assumptions, trips when the patch holds at least 62.5 µg (12.5 µg/ft²); 100% ÷ 20% = 5.

## Competitive Landscape & Strategic Edge
Mail-in laboratories offer accuracy but little coverage per sample. Fluorescent sprays help find sources but do not report average loading. Portable XRF performs well at 5 µg/ft², but it is generally professional equipment. Water-strip makers sell a sensitive, instrument-free readout, yet the searches found no use of it on dust extracts. The shared blind spot is treating the used cleaning pad as waste. A pad from 100 ft² at 5 µg/ft² could meet up to 500 µg of lead, so the sample can be enlarged instead of the detector improved. That surplus signal pays for dilution, safety margin and pooling of rooms, and the same pad also measures recontamination.

## Core Concept
**1. Area-indexed extraction.** The central step fixes the ratio of extraction liquid to floor area, so strip concentration depends on lead loading and not on room size. The trip point is:

R* = c* × v × D / ε

Here R* is lead removed per ft², c* is the strip threshold, v is acid volume per ft², D is total dilution, and ε is the fraction of pad lead that dissolves.

| Setting | Floors | Sills |
|---|---|---|
| c* | 15 ng/mL | 15 ng/mL |
| v | 2.5 mL/ft² | 20 mL/ft² |
| D | 10 | 10 |
| ε (design assumption) | 0.5 | 0.5 |
| **R\*** | **0.75 µg/ft²** | **6 µg/ft²** |
| Action level | 5 µg/ft² | 40 µg/ft² |

A 25 ft² crawl zone therefore uses 62.5 mL of acid and a 100 ft² floor uses 250 mL. Sills in one room are combined to about 3 ft², using 60 mL.

**2. Proof pass.** After normal wet cleaning and drying, tape off a zone of 25–100 ft² of smooth, hard floor.
- Dampen a new, undyed polyester flat-mop pad with no more than 10 mL of plain tap water.
- Wipe the zone in overlapping strokes, then again at right angles.
- Seal the pad in a zip bag with the measured volume of 0.1 M citric acid (19 g anhydrous food-grade acid per liter).
- Knead for one minute, stand for 30 minutes, knead again, and settle for 10 minutes.
- Confirm with pH paper that the liquid is below pH 3.5. If alkaline ash has consumed the acid, the test is invalid; clean again and repeat.
- Mix 1 mL of clear liquid with 9 mL of 0.05 M sodium bicarbonate (4.2 g/L) in an open cup. Let the fizzing stop, confirm pH 6.5–7.5, and dip the strip.

Citrate helps keep lead dissolved after neutralization. Dilution also weakens interference from acid, salts and soot. An ambiguous strip counts as positive.

**3. From lead removed to lead remaining.** If a pass captures fraction η of the wipeable lead, then:

- Lead before the pass = R/η
- Lead after the pass = R(1−η)/η

The design assumes η is at least 0.3. A negative floor result (R below 0.75) then means an average below 2.5 µg/ft² before the pass and below 1.75 µg/ft² after it. For sills, the "before" bound is 20 µg/ft². Both bounds stay below the action levels as long as η × ε is at least 0.075. This allows actual performance to be half the design value of 0.15 before the average-loading claim fails.

**4. Closed-loop maintenance.** The home is treated like a production line whose output sets the next process step. Dust returns at an unknown rate J over interval Δt. Under regular mopping, the balance settles where lead removed per pass equals lead arriving:

R = J × Δt

At steady state this holds regardless of pad efficiency, so the weekly pad directly measures refill from ducts, wall cavities and gaps. The household follows three rules, starting at seven days:

1. **Hold test (D = 10) positive:** clean again, repeat the proof pass, and halve the interval.
2. **Hold test negative:** keep the interval.
3. **Extend test (D = 5, trip point 0.375 µg/ft²) negative:** double the interval, up to 28 days.

The stricter test makes doubling safe. If R is below 0.375, the floor held less than 0.375/0.3 = 1.25 µg/ft² before the pass. Doubling the interval can at most double that, to 2.5 µg/ft², provided J does not rise. High winds, renovation, duct work or nearby debris removal reset the interval to seven days.

**5. Pooling rooms in place of diluent.** Every extract is already scaled to its own area, so other rooms' extracts can replace part of the dilution buffer. Combine 1 mL from each of five rooms with 5 mL of 0.35 M bicarbonate (29 g/L). Each room is still diluted tenfold, so a negative pool means every room is individually below R*. A positive pool triggers separate tests from the retained bags. The general limit is D/2 rooms per strip, or two rooms for the extend test.

**6. Matrix check and source finding.** On the first proof test, add 1 mL of a sealed 150 µg/L lead standard to 10 mL of a negative mixture. This adds about 14 ng/mL, near the threshold, so formal kits should use 1.5 mL (about 20 ng/mL), which must turn a fresh strip positive. Failure means the extract is suppressing the strip. The dose is only 0.225 µg of lead. If a room repeatedly trips, split it into separately bagged halves, or cover one suspect register with filter fabric for one interval. A clear drop identifies the likely source.

**Optional embodiment.** With children absent, run the HVAC fan for 30 minutes before the proof pass to provoke hidden dust. This may reveal reservoirs sooner but can contaminate clean rooms, so it is not part of the primary method.

## Physics & Logical Feasibility
At the floor trip point, a 25 ft² pad carries 18.75 µg of lead. Half dissolves into 62.5 mL, giving 150 ng/mL; tenfold dilution gives 15 ng/mL, the strip threshold. Ten milliliters of water in the pad lowers this by about 14%, within the design margin. The acid supplies about 19 milliequivalents, which should suit the light dust left after cleaning, but not heavy ash.

The critical assumptions are η ≥ 0.3, ε ≥ 0.5 and strip compatibility with neutralized citrate. None has been tested here. Lead bound in glassy ash may dissolve poorly, and embedded dust may lower η. The mass balance covers wipeable lead on smooth surfaces only, so carpet, upholstery and rough wood are excluded. A zone average can also hide a smaller hot patch.

## Implementation Readiness & Key Constraints
All components exist: flat pads, bags, food-grade acid, baking soda, pH paper, syringes and lead strips. Four validation steps come first:

1. Measure pad blanks and lead recovery using reference dust and real wildfire ash.
2. Measure η on vinyl, tile, laminate and sealed wood by comparing sequential pads with laboratory wipes.
3. Test strips in both citrate mixtures with added calcium, iron, copper, zinc and soot.
4. Run household usability trials with paired laboratory wipes.

If measured η or ε is lower than assumed, reducing v or D restores the trip point without new hardware. Strip supply is a dependency: [one manufacturer](https://sensafe.com/quick-lead-water-test/) indicated that it was selling remaining stock before a replacement. Each new strip lot or model needs its threshold rechecked. Validation and a printed kit appear achievable within two years.

## Utility & Purpose
The method answers two questions for families: is this floor's average lead loading below the action level now, and is lead coming back? A result takes roughly an hour, mostly waiting, and needs no power, phone or appointment. Renters can use it without altering the building, and dated strips and retained bags can support a request for professional testing. Uninsured households can reserve laboratory fees for rooms that fail or for final confirmation. The first use is a crawling child's 25 ft² play zone, followed by bedrooms, entries and sills. A negative result means "screened below the action level," not "lead-free," because no safe level of childhood lead exposure is known.

## Potential Applications & Impact
Relief groups could distribute the kit with cleaning supplies, and tenant organizations or health departments could collect results. Failed bags could go to laboratories for fuller analysis, focusing limited capacity on the worst homes. The same procedure could support families after lead-paint renovation, near demolition sites, or in homes of workers who carry lead dust home.

The broader contribution is a design rule: scale extraction volume to cleaned area, and a fixed-threshold test becomes a surface-loading test. With suitable strips and extraction chemistry, this could extend to cadmium or arsenic. Repeated pad results could also give researchers rare data on how quickly smoke-damaged homes recontaminate, improving guidance on duct cleaning and reinspection.

## Market/Adoption Feasibility (If Applicable)
Current strips retail at about [$15 each](https://www.freshwatersystems.com/products/lead-water-test) ($29.99 for two). Other supplies are estimated at $1–2 per zone. Five separate initial tests plus four pooled follow-ups would use nine strips, or about $135, plus an estimated $25–50 in supplies and one additional $15 matrix check. Pooling lowers routine strip cost to $3 per room. A single test may cost no less than a laboratory wipe, so the advantage is coverage, speed and pooled repetition. Bulk purchasing could reduce costs. Adoption depends on published validation, multilingual pictorial instructions, premeasured acid sachets and acceptance as a screening step before accredited clearance.

## Risk & Counterarguments
False reassurance is the main danger, whether from poor wiping, insoluble lead, strip suppression or averaging over a hot patch. Small crawl zones, the spike check and laboratory confirmation reduce it. Composite laboratory wipes also narrow the coverage advantage. Results cannot replace accredited analysis for legally required clearance, and EPA has [not approved color tests for lead in dust](https://pubs.rsc.org/en/content/articlehtml/2026/ay/d5ay01275a). The method does not detect asbestos, arsenic or organic smoke residues. Users need gloves, and children must stay away from bags and standards. Citric acid must never contact bleach, which can release chlorine gas. Waste should follow local rules. Landlords must not use a negative strip to deny proper testing.

## Open Questions & Future Research Directions
How much lead does citric acid recover from different urban fire ashes? How does capture efficiency change over successive passes and across worn floors? Which zone size best balances cost against missed hot patches? Trials should also establish false-negative rates near 5 µg/ft² and compare novice with trained users. Further work could develop strips designed for citrate extracts, validate carpet-specific vacuum sampling, and test whether register-covering experiments correctly identify HVAC sources. The seven-day starting interval and 28-day ceiling are engineering choices that should be revised using measured recontamination rates. Community programs could compare pooled results with periodic laboratory wipes.

## Novelty Threshold Justification
**Medium Novelty**, as a cross-domain synthesis. The closest prior art found is the [NCHH cloth study](https://nchh.org/resource-library/Electrostatic_Cloth_and_Wet_Cloths_Field_Study_in_Residential_Housing_Final_Report.pdf), which discloses whole-floor dust concentration with visual grading. NIOSH 9105 discloses chemical detection on wipes. Neither is claimed as new. The new elements relative to them are: extraction volume indexed to floor area, giving one trip point for any room; a capture-efficiency bound converting removed lead into remaining lead; a two-dilution rule controlling the recleaning interval; and pooled room extracts replacing diluent while preserving each room's threshold. Three searches found no such combination, but they were not an exhaustive patent search.

## References & Prior Art Checks
- [NCHH, Electrostatic Cloth and Wet Cloths Field Study](https://nchh.org/resource-library/Electrostatic_Cloth_and_Wet_Cloths_Field_Study_in_Residential_Housing_Final_Report.pdf)
- [NIOSH Method 9105](https://www.cdc.gov/niosh/docs/2003-154/pdfs/9105.pdf)
- [RSC *Analytical Methods*, adhesive tape and XRF, 2026](https://pubs.rsc.org/en/content/articlehtml/2026/ay/d5ay01275a)
- [NIST, ultrasonic extraction of wipes](https://www.govinfo.gov/content/pkg/GOVPUB-C13-3e8541cd559fc8f65f933df6d5f744cc/pdf/GOVPUB-C13-3e8541cd559fc8f65f933df6d5f744cc.pdf)
- [FluoroSpec dust guide](https://detectlead.com/blogs/news/lead-dust-testing-with-fluoro-spec)
- [SenSafe strip](https://sensafe.com/quick-lead-water-test/)

Search excerpts, not full documents, were reviewed.

**Prior art searched:**
1. "whole-room floor cleaning pad or mop cloth used as lead dust sample, acid extraction in bag, lateral flow or colorimetric strip, household lead dust loading test per square foot". Used: NCHH, NIOSH 9105, NIST.
2. "DIY lead dust wipe test kit homeowner 5 µg/ft² floor action level detection limit fluorescent perovskite or immunoassay strip field screening wildfire homes". Used: RSC paper, FluoroSpec guide.
3. "lead lateral flow immunoassay test strip 15 ppb drinking water price per test pH range, applied to dust wipe extract; mail-in lead dust wipe lab analysis price per sample". Used: SenSafe, Fresh Water Systems. No dust-wipe laboratory price or strip pH range was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/floor-area-indexed-mop-pad-extraction-for-household-verification-of-lead-dust-after-wildfire)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-floor-area-indexed-mop-pad-extraction-for-household-verification-of-lead-dust-after-wildfire)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-floor-area-indexed-mop-pad-extraction-for-household-verification-of-lead-dust-after-wildfire)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Floor-Area-Indexed-Mop-Pad-Extraction-for-Household-Verification-of-Lead-Dust-After-Wildfire.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Floor-Area-Indexed-Mop-Pad-Extraction-for-Household-Verification-of-Le.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Floor-Area-Indexed-Mop-Pad-Extraction-for-Household-Verification-of-.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/JP36YZwbHtxOYwMyu8CpAREWPSRBm5YQTevZlQPr8s8)
- [View Implementation Guide on Arweave](https://arweave.net/Pp5HSLC3mqk0JiSASMEUf9pnfeqwbsW1DX241YZAOns)

**Suggested Citation:**
> Unpatentable.org (2026). *Floor-Area-Indexed Mop Pad Extraction for Household Verification of Lead Dust After Wildfire.* Defensive Publication Series.
> https://unpatentable.org/innovation/floor-area-indexed-mop-pad-extraction-for-household-verification-of-lead-dust-after-wildfire

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Disaster Response",
  "published": "2026-12-29",
  "arweave_main_tx": "JP36YZwbHtxOYwMyu8CpAREWPSRBm5YQTevZlQPr8s8",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "Pp5HSLC3mqk0JiSASMEUf9pnfeqwbsW1DX241YZAOns",
  "value_unlocked": "$0.67B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
