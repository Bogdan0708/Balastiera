# Design Spec: Balastiera_Concept PRO INFRA Project Package

**Data:** 2026-03-18
**Status:** Aprobat
**Abordare:** Flat Markdown + Single YAML (Approach A)

## Context

Pachet complet de documente-șablon pentru un proiect de finanțare PRO INFRA (Fondul pentru Modernizare, MTI) — investiție în eficiență energetică pentru o balastieră (exploatare agregate minerale) din Valea Izei, Maramureș. Toate documentele sunt în limba română, destinate utilizării de către un consultant uman și un avocat. YAML-ul servește ca referință centralizată, nu ca sursă de date automatizată.

## Decisions

- **Locație:** Iza river, corridor Săcel–Sighetu Marmației, Maramureș — chosen for lower permitting risk vs. Tisa
- **Solicitant:** Fictional — SC Balastiera Concept SRL, all identity fields are `[TODO]` placeholders
- **Consumer:** Human consultant working in Word — simple `[de completat]` / `[TODO]` markers, no template variables
- **Format:** Single YAML config + standalone Markdown documents. No cross-file dependencies.
- **Renewables:** Full treatment — on-site PV sizing, cost, EMS integration, PPA alternative, justification for 10% scoring criterion
- **Legal references:** Generic only — `conform legislației naționale în vigoare [TODO]`, never fabricated article numbers

## Repository Structure

```
Balastiera_Concept_PRO_INFRA/
├── config/
│   └── project_config.yaml
├── 01_Administrativ/
│   ├── 01_Sinteza_proiect.md
│   ├── 02_Declaratii_angajamente.md
│   └── 03_Checklist_documente.md
├── 02_Tehnic/
│   ├── 01_Descriere_tehnica.md
│   ├── 02_Indicatori_tehnici.md
│   └── 03_Matrice_riscuri.md
├── 03_Energie/
│   ├── 01_Audit_energetic_schelet.md
│   ├── 02_Calcul_EUR_per_MWh.md
│   └── 03_Surse_regenerabile.md
├── 04_Mediu/
│   ├── 01_Cadru_reglementar.md
│   └── 02_Evaluare_impact_mediu.md
├── 05_Financiar/
│   ├── 01_Buget_detaliat.md
│   └── 02_Analiza_cost_beneficiu.md
├── 06_Anexe/
│   ├── 01_Lista_anexe.md
│   └── 02_Scrisoare_intentie_clienti.md
└── README.md
```

**16 files total:** 1 YAML + 14 Markdown + 1 README.

## Section 1: Config YAML (`config/project_config.yaml`)

Central reference file with all project parameters. Sections:

### Identitate solicitant
- `project_name`, `applicant_name` (SC Balastiera Concept SRL), `cui`, `nr_registru_comert`, `caen_code_primary`, `caen_code_secondary`, `reprezentant_legal`

### Locație (Iza-specific)
- Single location entry: `judet: Maramureș`, `uat: [TODO]`, `zona: Valea Izei, corridor Săcel–Sighetu Marmației`, `coordonate_gps`, `tip_proprietate` (concesiune/închiriere/proprietate), `numar_cadastral`, `suprafata_exploatare_ha`

### Echipamente existente (situația "before")
List of items, each with: `denumire`, `tip_combustibil` (motorină/electricitate), `putere_kw`, `consum_specific`, `ore_functionare_an`, `consum_anual_kwh`, `consum_anual_litri_motorina`

### Echipamente noi (situația "after")
Same structure — electric/low-emission replacements.

### Consum energetic
- `baseline_total_kwh_an`, `baseline_motorina_litri_an`, `baseline_total_mwh_an`
- `post_project_total_kwh_an`, `post_project_motorina_litri_an`, `post_project_total_mwh_an`
- `economii_mwh_an` (delta)

### Prețuri energie
- `pret_electricitate_eur_kwh`, `pret_motorina_eur_litru`, `curs_eur_ron`

### CAPEX
- `echipamente_noi_eur`, `montaj_punere_functiune_eur`, `sistem_ems_eur`, `parc_fotovoltaic_eur`, `alte_cheltuieli_eligibile_eur`, `total_eligibil_eur`
- `cheltuieli_neeligibile_eur` (construcții, proiectare, consultanță)
- `total_proiect_eur`

### Finanțare
- `ajutor_solicitat_eur`, `contributie_proprie_eur`, `tva_neeligibil_eur`

### Indicator punctaj
- `indicator_eur_per_mwh` (= ajutor_solicitat / economii_mwh_an) — 90% scoring criterion
- `renewable_energy_share_percent` — 10% scoring criterion

### Surse regenerabile
- `tip_sursa` (fotovoltaic on-site / PPA / mixt), `putere_instalata_kwp`, `productie_estimata_kwh_an`, `procent_din_consum_total`, `cost_instalare_eur`, `tip_contract_ppa`

### Timeline
- `data_start`, `data_finalizare` (max 30.06.2030), `etape_majore` (list of milestone name + date pairs)

All values: realistic placeholder numbers, every value commented `# TODO: de actualizat cu date reale`.

## Section 2: Administrative Documents (`01_Administrativ/`)

### `01_Sinteza_proiect.md` — Project Summary (max 3 pages)
1. **Date solicitant** — name, CUI, CAEN, headquarters, legal representative
2. **Descrierea proiectului** — Iza valley gravel pit, electrification investment, EMS, modernization
3. **Obiective** — reduce energy consumption, electrify extraction/sorting, install EMS, integrate renewables
4. **Indicatori cheie** — mini-table: economii energie (MWh/an), indicator EUR/MWh, reducere emisii CO₂ (t/an), procent surse regenerabile
5. **Buget și finanțare** — total eligibil, ajutor solicitat, contribuție proprie
6. **Calendar** — high-level milestones

### `02_Declaratii_angajamente.md` — Declarations & Commitments
8-10 standard declarations:
- Eligibility (not in difficulty, no criminal convictions)
- No outstanding debts to state budget
- State aid compliance (no double funding, cumulation rules)
- Environmental compliance commitment
- Equal opportunities & non-discrimination
- Data accuracy commitment
- Commitment to maintain investment for minimum period
- Each: generic text + `[TODO – de adaptat la modelul oficial din Ghidul Solicitantului]`

### `03_Checklist_documente.md` — Document Checklist
Markdown table: `Nr. crt. | Document | Obligatoriu/Opțional | Status | Observații`
~25-30 rows: cerere finanțare, certificat constatator ONRC, bilanțuri (3 ani), certificat fiscal ANAF, certificat fiscal local, extras CF, contract concesiune/închiriere, audit energetic, oferte echipamente, deviz estimativ, plan de situație, acord de mediu/clasare, aviz gospodărire ape, declarații, scrisori de intenție, etc.

## Section 3: Technical Documentation (`02_Tehnic/`)

### `01_Descriere_tehnica.md` — Technical Description
1. **Locație și context** — Iza valley, proximity to DN18, role in supply chain for transport infrastructure
2. **Flux tehnologic actual ("before")** — diesel excavators, diesel loaders, older electric crushers/screens, diesel dumpers
3. **Flux tehnologic propus ("after")** — electric/hybrid excavator, electric loader, modernized crushing/screening, electric conveyors, EMS
4. **Comparativ echipamente** — table: each item old vs. new, fuel type, power, annual consumption
5. **Sistem EMS** — real-time monitoring, automated load optimization, PV integration, reporting dashboard
6. **Integrarea sursei regenerabile** — how on-site PV feeds into electrical system, metering, EMS management

### `02_Indicatori_tehnici.md` — Production Indicators
Tables:
- Before/after comparison: capacity (t/h), annual production (t/an), specific energy consumption (kWh/t), total consumption (MWh/an), CO₂ emissions (t/an)
- Aggregate types produced (sort 0-4, 4-8, 8-16, 16-32, ballast) with annual tonnage

### `03_Matrice_riscuri.md` — Risk Matrix
Table: `Risc | Categorie | Probabilitate | Impact | Nivel | Măsuri de mitigare`
Categories: Tehnic, Mediu, Financiar, Implementare. ~12-15 risks with placeholder mitigation.

## Section 4: Energy Section (`03_Energie/`) — Critical for Scoring

### `01_Audit_energetic_schelet.md` — Energy Audit Skeleton
1. **Obiectul auditului** — installation identification, perimeter, reference period
2. **Metodologie** — generic reference to energy efficiency legislation and audit standards. `[TODO – completat de auditor energetic autorizat]`
3. **Situația de referință** — by source: motorină (litri/an → MWh at 10.0 kWh/l), electricitate (kWh/an), broken down by equipment. Total baseline MWh/an.
4. **Scenariul cu proiect** — same structure, diesel eliminated/reduced, efficient electricity. Total post-project MWh/an.
5. **Calculul economiilor** — `Economii = Baseline - Post-proiect` (MWh/an)
6. **Conversie EUR/MWh** — link to dedicated calculation document
7. **Concluzii** — template for auditor
8. **Notă** — disclaimer: skeleton for authorized ANRE energy auditor

### `02_Calcul_EUR_per_MWh.md` — EUR/MWh Indicator (90% of Score)
1. **Formula:** `Indicator = Ajutor solicitat (EUR) / Economii energie (MWh/an)`. Lower = better. Ranked ascending.
2. **Calculation table:** Consum referință, Consum după proiect, Economii, Ajutor solicitat, Indicator EUR/MWh — with Valoare, Unitate, Sursa columns
3. **Optimization strategies:** maximize diesel replacement savings, minimize requested aid, include all legitimate EMS savings, must be auditor-defensible
4. **Sensitivity analysis:** placeholder table varying aid ±10% and savings ±10%

### `03_Surse_regenerabile.md` — Renewables (10% of Score)
1. **Options overview:** on-site PV, PPA, hybrid
2. **On-site PV sizing:** annual consumption post-project → target % → required kWh/an → irradiance Maramureș (~1,050-1,150 kWh/m²/an) → kWp needed → area m². Placeholder: ~150 kWp → ~180,000 kWh/an.
3. **PV cost breakdown:** panels, inverters, mounting, cabling, connection, commissioning. EUR/kWp reference range.
4. **EMS integration:** PV monitoring, surplus management, self-consumption optimization, renewable share reporting
5. **PPA alternative:** key terms, certification (guarantees of origin), duration, price
6. **Renewable share justification:** `% renovabil = (PV on-site + PPA certificat) / consum total post-proiect × 100`
7. **Supporting documents needed:** PV offer, feasibility study, draft PPA, GO certificates

## Section 5: Environmental & Regulatory (`04_Mediu/`) — Iza-specific

### `01_Cadru_reglementar.md` — Regulatory Framework
1. **Required permits/approvals:**
   - Acord/Autorizație de mediu — APM Maramureș
   - Aviz gospodărire ape — SGA Maramureș / ABA Someș-Tisa
   - Licență exploatare — ANRM
   - Autorizație de construire — primăria UAT
   - Aviz urbanism / certificat de urbanism — CJ Maramureș / primărie
   - Plan de refacere mediu — aprobat APM
   - Each: authority, estimated timeline, `[TODO]`
2. **Iza Valley specifics:**
   - UNESCO wooden churches proximity — visual impact assessment
   - PUG/PATZ zoning compatibility
   - Mountain-river flood regime — special ABA requirements
   - Protected ichthyofauna — possible Natura 2000 appropriate assessment
3. **General legislative framework** — list of domains with `[TODO – referință lege cadru]`

### `02_Evaluare_impact_mediu.md` — EIA Template
By environmental factor:
1. **Apă** — turbidity, flow alteration, groundwater, wash water. Measures: settling basin, water recirculation, upstream/downstream monitoring.
2. **Aer** — dust from sorting/handling, emissions (reduced by electrification). Measures: road spraying, conveyor enclosure, filters.
3. **Sol** — excavation, temporary waste rock, oil spill risk (reduced). Measures: waterproofing, waste rock management plan.
4. **Biodiversitate** — Iza ichthyofauna, riparian vegetation, terrestrial fauna. Measures: seasonal restrictions (fish spawning), ecological corridor, compensatory planting.
5. **Peisaj și patrimoniu cultural** — Iza Valley visual impact. Measures: slope profiling, vegetation screening, height limits.
6. **Zgomot și vibrații** — impact on adjacent settlements. Measures: daytime schedule, electric equipment (quieter), noise monitoring.
7. **Trafic** — aggregate trucks on local roads. Measures: agreed route, tonnage/hour limits, road maintenance.
8. **Plan de refacere** — post-exploitation: terrain reprofiling, landscape reintegration, possible fish pond/recreational lake, planting.
9. **Monitorizare** — parameters (water, air, noise), frequency, responsible party.

Each section: narrative + `[TODO – de completat cu date specifice din studiul de impact]`.

## Section 6: Financial (`05_Financiar/`)

### `01_Buget_detaliat.md` — Detailed Budget
1. **Eligible costs table:** excavator electric, loader electric, crushing/screening line, conveyors, EMS, PV park, commissioning — each with EUR value `[TODO]`
2. **Non-eligible costs table** (clearly marked): construction, engineering, consultancy, VAT
3. **Funding summary table:** total project, total eligible, requested aid, own contribution (eligible), own contribution (non-eligible), aid intensity %
4. **Notes:** `[TODO – verify ceilings and max intensity per current PRO INFRA scheme]`

### `02_Analiza_cost_beneficiu.md` — Cost-Benefit Analysis
1. **Total CAPEX** — reference to budget
2. **Annual energy savings** — MWh/an × energy price = EUR/an. Separate diesel and electricity lines.
3. **Payback without aid** — CAPEX / annual savings = X years
4. **Payback with aid** — (CAPEX - aid) / annual savings = Y years
5. **PV additional revenue** — avoided cost or feed-in value
6. **10-year analysis** — year-by-year table: investment, cumulative savings, net flow, with/without aid
7. **Price risk** — sensitivity to ±20% electricity/diesel price changes, EUR/RON fluctuation
8. **Conclusion** — template: project viable with/without aid, aid accelerates payback from X to Y years

## Section 7: Annexes (`06_Anexe/`)

### `01_Lista_anexe.md` — Master Annex Checklist
Table: `Nr. | Anexă | Tip document | Responsabil | Status`
~25-30 rows covering all required supporting documents.

### `02_Scrisoare_intentie_clienti.md` — Letter of Intent Template
- Header: client company data (infrastructure constructor)
- Body: confirms awareness of Balastiera Concept production, interest in purchasing aggregates (types, estimated quantities) for transport infrastructure in Maramureș
- Signature block
- Note: `[TODO – personalizat per client; minim 2-3 scrisori recomandate]`

## README.md

Brief repo overview: what this package is, how to use it (open any .md in Word or editor, fill in [TODO] fields, consult project_config.yaml for centralized assumptions), disclaimer that all documents are templates requiring professional legal and technical review.
