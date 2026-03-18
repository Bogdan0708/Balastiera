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
- **Cererea de finanțare (formularul oficial):** Lives outside this package — it is an MTI-issued form that the consultant fills separately. The checklist references it as a required document but we do not template it.
- **Scoring weights:** 90% EUR/MWh, 10% renewable share — these are assumptions based on the published PRO INFRA schema description. `[TODO – de confirmat cu versiunea finală a Ghidului Solicitantului]`

## Formatting Conventions

All Markdown files follow these rules:

- **Heading levels:** `#` for document title, `##` for major sections, `###` for subsections. No deeper than `####`.
- **Tables:** Pipe-delimited Markdown (no HTML tables).
- **Placeholders:** `[TODO – descriere]` for items requiring legal/technical input from a specialist. `[de completat]` for simple data fields the consultant fills in. These are distinct: `[TODO]` = needs expert, `[de completat]` = needs data.
- **Key naming in YAML:** `snake_case`, Romanian words, no diacritics in keys (e.g., `pret_electricitate` not `preț_electricitate`).
- **Comments in YAML:** `# TODO: de actualizat cu date reale` on every placeholder value.
- **Per-file header:** Each `.md` file starts with a title (`# Titlul documentului`) and a metadata block:
  ```
  **Proiect:** Balastiera_Concept
  **Schema:** PRO INFRA — Fondul pentru Modernizare
  **Versiune:** DRAFT v0.1 — [TODO – data actualizării]
  ```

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
- `project_name`, `applicant_name` (SC Balastiera Concept SRL), `cui`, `nr_registru_comert`, `caen_code_primary`, `reprezentant_legal`

Note: `caen_code_secondary` is intentionally omitted. If the applicant has a secondary CAEN relevant to the project, it should be added to the Sinteza and Declarații documents manually.

### Locație (Iza-specific)
- Single location entry: `judet: Maramures`, `uat: [TODO]`, `zona: Valea Izei, corridor Sacel–Sighetu Marmatiei`, `coordonate_gps`, `tip_proprietate` (concesiune/închiriere/proprietate), `numar_cadastral`, `suprafata_exploatare_ha`

### Echipamente existente (situația "before")
List of items, each with: `denumire`, `tip_combustibil` (motorină/electricitate), `putere_kw`, `consum_specific`, `ore_functionare_an`, `consum_anual_kwh`, `consum_anual_litri_motorina`

### Echipamente noi (situația "after")
Same structure — electric/low-emission replacements.

### Factori de conversie
- `factor_conversie_motorina_kwh_per_litru: 10.0` — standard diesel-to-kWh factor, used consistently across all documents
- `factor_emisii_motorina_kg_co2_per_litru: 2.67` — diesel CO₂ emission factor
- `factor_emisii_retea_electrica_kg_co2_per_kwh: 0.30` — Romanian grid average CO₂ emission factor `# TODO: de actualizat cu factorul oficial ANRE/Transelectrica`

### Consum energetic
All values in MWh/an (single unit to avoid inconsistency):
- `baseline_total_mwh_an`, `baseline_motorina_mwh_an`, `baseline_electricitate_mwh_an`
- `post_project_total_mwh_an`, `post_project_motorina_mwh_an`, `post_project_electricitate_mwh_an`
- `economii_mwh_an` (delta)

### Prețuri energie
- `pret_electricitate_eur_kwh`, `pret_motorina_eur_litru`, `curs_eur_ron`

### CAPEX — placeholder value ranges for the developer

| Field | Placeholder value (EUR) | Realistic range |
|---|---|---|
| `echipamente_noi_eur` | 1,500,000 | 800,000 – 3,000,000 |
| `montaj_punere_functiune_eur` | 150,000 | 80,000 – 300,000 |
| `sistem_ems_eur` | 80,000 | 40,000 – 150,000 |
| `parc_fotovoltaic_eur` | 120,000 | 80,000 – 250,000 |
| `alte_cheltuieli_eligibile_eur` | 50,000 | 20,000 – 100,000 |
| `total_eligibil_eur` | 1,900,000 | computed sum |
| `cheltuieli_neeligibile_eur` | 200,000 | 100,000 – 400,000 |
| `total_proiect_eur` | 2,100,000 | computed sum |

### Finanțare
- `ajutor_solicitat_eur: 1,500,000` `# TODO: de actualizat` — placeholder ~79% intensity
- `contributie_proprie_eur: 600,000` `# TODO: de actualizat`
- `tva_neeligibil_eur: 399,000` `# TODO: de actualizat`
- `intensitate_ajutor_percent: 79` `# TODO: de verificat plafonul maxim conform schemei PRO INFRA`

### Indicator punctaj
- `indicator_eur_per_mwh` (= ajutor_solicitat / economii_mwh_an) — 90% scoring criterion `[TODO – de confirmat cu Ghidul Solicitantului]`
- `renewable_energy_share_percent` — 10% scoring criterion `[TODO – de confirmat cu Ghidul Solicitantului]`

### Energie — placeholder value ranges

| Parameter | Placeholder | Realistic range | Unit |
|---|---|---|---|
| `baseline_total_mwh_an` | 2,800 | 1,500 – 5,000 | MWh/an |
| `post_project_total_mwh_an` | 1,600 | 800 – 3,000 | MWh/an |
| `economii_mwh_an` | 1,200 | 500 – 2,500 | MWh/an |
| `indicator_eur_per_mwh` | 1,250 | 500 – 3,000 | EUR/MWh |

### Surse regenerabile
- `tip_sursa: fotovoltaic_on_site`, `putere_instalata_kwp: 150`, `productie_estimata_kwh_an: 180000`, `procent_din_consum_total: 11.25`, `cost_instalare_eur: 120000`
- Optional PPA fields: `tip_contract_ppa`, `furnizor_ppa`, `pret_ppa_eur_kwh`, `durata_contract_ani`

### Timeline
- `data_start: 2026-Q4`, `data_finalizare: 2029-Q2` (max 30.06.2030), `etape_majore` (list of milestone name + date pairs)

All values: realistic placeholder numbers as shown in the ranges above, every value commented `# TODO: de actualizat cu date reale`.

### YAML sample (first 15 lines)

```yaml
# ============================================================
# Balastiera_Concept — PRO INFRA Project Configuration
# All values are PLACEHOLDERS — update with real data
# ============================================================

project_name: "Balastiera_Concept"              # TODO: de actualizat cu date reale
applicant_name: "SC Balastiera Concept SRL"      # TODO: de actualizat cu date reale
cui: "RO00000000"                                # TODO: de actualizat cu date reale
nr_registru_comert: "J24/0000/2020"              # TODO: de actualizat cu date reale
caen_code_primary: "0812"                        # TODO: verificat cod CAEN exact
reprezentant_legal: "[de completat]"             # TODO: de actualizat cu date reale

locatie:
  judet: "Maramures"
  uat: "[de completat]"                          # TODO: de actualizat cu date reale
```

## Section 2: Administrative Documents (`01_Administrativ/`)

### `01_Sinteza_proiect.md` — Project Summary (max 3 pages)
1. **Date solicitant** — name, CUI, CAEN, headquarters, legal representative
2. **Descrierea proiectului** — Iza valley gravel pit, electrification investment, EMS, modernization
3. **Obiective** — reduce energy consumption, electrify extraction/sorting, install EMS, integrate renewables
4. **Indicatori cheie** — mini-table: economii energie (MWh/an), indicator EUR/MWh, reducere emisii CO₂ (t/an), procent surse regenerabile
5. **Buget și finanțare** — total eligibil, ajutor solicitat, contribuție proprie
6. **Calendar** — high-level milestones
7. **Conformitate DNSH** — paragraph stating project alignment with Do No Significant Harm principles (climate, water, circular economy, pollution, biodiversity) with `[TODO – de dezvoltat dacă Ghidul Solicitantului solicită evaluare DNSH explicită]`

### `02_Declaratii_angajamente.md` — Declarations & Commitments
8-10 standard declarations:
- Eligibility (not in difficulty, no criminal convictions)
- No outstanding debts to state budget
- State aid compliance (no double funding, cumulation rules)
- Environmental compliance commitment
- Equal opportunities & non-discrimination
- Data accuracy commitment
- Commitment to maintain investment for minimum period
- DNSH commitment — declaration that the investment does no significant harm to environmental objectives
- Each: generic text + `[TODO – de adaptat la modelul oficial din Ghidul Solicitantului]`

### `03_Checklist_documente.md` — Document Checklist
Markdown table: `Nr. crt. | Document | Obligatoriu/Opțional | Status | Observații`

Explicit row list (27 rows):
1. Cerere de finanțare (formularul oficial MTI)
2. Certificat constatator ONRC (nu mai vechi de 30 zile)
3. Act constitutiv și modificări
4. Bilanț contabil anul N-1
5. Bilanț contabil anul N-2
6. Bilanț contabil anul N-3
7. Certificat de atestare fiscală ANAF
8. Certificat de atestare fiscală autoritate locală
9. Extras de carte funciară (nu mai vechi de 30 zile)
10. Contract de concesiune / închiriere / proprietate teren
11. Certificat de urbanism
12. Autorizație de construire (dacă e cazul)
13. Acord de mediu / Decizie de clasare
14. Aviz de gospodărire a apelor
15. Licență de exploatare ANRM / Permis de exploatare
16. Audit energetic (realizat de auditor autorizat ANRE)
17. Oferte de preț echipamente (minim 2 per categorie)
18. Deviz estimativ general
19. Plan de situație / Schiță amplasament
20. Memoriu tehnic / Descriere tehnică investiție
21. Analiza cost-beneficiu
22. Declarație de eligibilitate
23. Declarație privind ajutoarele de stat
24. Declarație privind lipsa dublei finanțări
25. Declarație angajament menținere investiție
26. Scrisori de intenție de la clienți (opțional)
27. Documentație surse regenerabile (ofertă PV / draft PPA)

Note: `[TODO – de verificat cu checklist-ul oficial din Ghidul Solicitantului, versiunea în vigoare la data depunerii]`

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
- CO₂ calculation methodology: uses emission factors from `project_config.yaml` (diesel: 2.67 kgCO₂/l, grid electricity: 0.30 kgCO₂/kWh). Formula: `CO₂_baseline = litri_motorina × 2.67 + kWh_electricitate × 0.30`, same for post-project. Difference = reduction.

### `03_Matrice_riscuri.md` — Risk Matrix
Table: `Risc | Categorie | Probabilitate (S/M/R) | Impact (S/M/R) | Nivel | Măsuri de mitigare`

Explicit risk list (14 risks):

**Tehnic (4):**
1. Întârziere livrare echipamente electrice — M/R/Mediu — diversificarea furnizorilor, clauze contractuale
2. Probleme de integrare echipamente noi cu infrastructura existentă — S/M/Scăzut — testare pilot, suport tehnic furnizor
3. Performanță energetică sub așteptări — S/R/Mediu — audit energetic riguros, garanții performanță
4. Defecțiuni EMS / sistem monitorizare — S/M/Scăzut — contract mentenanță, redundanță senzori

**Mediu (4):**
5. Întârziere obținere acord de mediu (sensibilitate Valea Izei) — M/R/Ridicat — depunere timpurie, studiu impact complet, consultare APM
6. Condiții restrictive de la ABA Someș-Tisa (regim hidrologic) — M/M/Mediu — studiu hidrologic detaliat, proiectare adaptată
7. Opoziție comunitate locală (patrimoniu cultural) — S/M/Scăzut — consultare publică, plan refacere mediu atractiv
8. Natura 2000 evaluare adecvată necesară — S/R/Mediu — verificare timpurie cu APM, screening Natura 2000

**Financiar (3):**
9. Creștere prețuri echipamente peste buget — M/M/Mediu — marjă de contingență, actualizare oferte
10. Fluctuație curs EUR/RON — M/S/Scăzut — monitorizare, clauze de actualizare
11. Modificare prețuri energie (afectează calculul economiilor) — M/M/Mediu — analiză sensibilitate, scenarii multiple

**Implementare (3):**
12. Modificare/revizuire schemă PRO INFRA pe parcurs — M/R/Ridicat — monitorizare continuă, consultant dedicat
13. Indisponibilitate contractori montaj — S/M/Scăzut — identificare timpurie, contracte cadru
14. Depășire termen implementare (deadline 30.06.2030) — S/R/Mediu — calendar cu marjă, monitorizare jaloane

## Section 4: Energy Section (`03_Energie/`) — Critical for Scoring

### `01_Audit_energetic_schelet.md` — Energy Audit Skeleton
1. **Obiectul auditului** — installation identification, perimeter, reference period
2. **Metodologie** — generic reference to energy efficiency legislation and audit standards. Conversion factors from `project_config.yaml` (diesel 10.0 kWh/l). `[TODO – completat de auditor energetic autorizat ANRE]`
3. **Situația de referință** — by source: motorină (litri/an → MWh using factor 10.0 kWh/l from config), electricitate (kWh/an → MWh), broken down by equipment. Total baseline MWh/an.
4. **Scenariul cu proiect** — same structure, diesel eliminated/reduced, efficient electricity. Total post-project MWh/an.
5. **Calculul economiilor** — `Economii = Baseline - Post-proiect` (MWh/an)
6. **Calculul reducerii emisiilor CO₂** — using emission factors from config: `Reducere CO₂ = CO₂_baseline - CO₂_post_proiect` (t CO₂/an)
7. **Conversie EUR/MWh** — link to dedicated calculation document
8. **Concluzii** — template for auditor
9. **Notă** — disclaimer: skeleton for authorized ANRE energy auditor

### `02_Calcul_EUR_per_MWh.md` — EUR/MWh Indicator (90% of Score)
1. **Formula:** `Indicator = Ajutor solicitat (EUR) / Economii energie (MWh/an)`. Lower = better. Ranked ascending. `[TODO – de confirmat formula exactă cu Ghidul Solicitantului]`
2. **Calculation table:** Consum referință, Consum după proiect, Economii, Ajutor solicitat, Indicator EUR/MWh — with Valoare, Unitate, Sursa columns
3. **Optimization strategies:** maximize diesel replacement savings, minimize requested aid, include all legitimate EMS savings, must be auditor-defensible
4. **Sensitivity analysis:** placeholder table varying aid ±10% and savings ±10%

### `03_Surse_regenerabile.md` — Renewables (10% of Score)
1. **Options overview:** on-site PV, PPA, hybrid
2. **On-site PV sizing:** annual consumption post-project → target % → required kWh/an → irradiance Maramureș (~1,050-1,150 kWh/m²/an) → kWp needed → area m². Placeholder: ~150 kWp → ~180,000 kWh/an (consistent with config YAML).
3. **PV cost breakdown:** panels, inverters, mounting, cabling, connection, commissioning. EUR/kWp reference range (~700-1,000 EUR/kWp for ground-mounted).
4. **EMS integration:** PV monitoring, surplus management, self-consumption optimization, renewable share reporting
5. **PPA alternative:** key terms, certification (guarantees of origin), duration, price
6. **Renewable share justification:** `% renovabil = (PV on-site + PPA certificat) / consum total post-proiect × 100`. `[TODO – de confirmat metoda de calcul cu Ghidul Solicitantului]`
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
10. **Conformitate DNSH** — summary paragraph on how the project aligns with Do No Significant Harm across the six environmental objectives. `[TODO – de dezvoltat dacă Ghidul Solicitantului solicită evaluare DNSH separată]`

Each section: narrative + `[TODO – de completat cu date specifice din studiul de impact]`.

## Section 6: Financial (`05_Financiar/`)

### `01_Buget_detaliat.md` — Detailed Budget
1. **Eligible costs table:** excavator electric, loader electric, crushing/screening line, conveyors, EMS, PV park, commissioning — each with EUR placeholder values from config ranges
2. **Non-eligible costs table** (clearly marked): construction, engineering, consultancy, VAT
3. **Funding summary table:** total project, total eligible, requested aid, own contribution (eligible), own contribution (non-eligible), aid intensity %
4. **Notes:** `[TODO – de verificat plafoane maxime și intensitate maximă admisă conform schemei PRO INFRA în vigoare la data depunerii]`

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

Uses the same 27-row list from `03_Checklist_documente.md` but oriented as an annex tracking table (which annexes are ready, who is responsible for producing each one).

### `02_Scrisoare_intentie_clienti.md` — Letter of Intent Template
- Header: client company data (infrastructure constructor)
- Body: confirms awareness of Balastiera Concept production, interest in purchasing aggregates (types, estimated quantities) for transport infrastructure in Maramureș
- Signature block
- Note: `[TODO – personalizat per client; minim 2-3 scrisori recomandate]`

## Section 8: README.md

Structured as follows:

1. **Titlu:** Balastiera_Concept — Pachet documente PRO INFRA
2. **Ce este acest repo:** pachet de șabloane și documente de referință pentru o cerere de finanțare PRO INFRA (Fondul pentru Modernizare) — investiție în eficiență energetică pentru o balastieră din Valea Izei, Maramureș
3. **Cum se utilizează:**
   - Deschideți `config/project_config.yaml` și actualizați valorile placeholder cu date reale
   - Deschideți fiecare fișier `.md` în editor sau Word (via copy-paste sau pandoc)
   - Completați toate câmpurile marcate `[de completat]` și `[TODO]`
   - Consultați un avocat și un consultant de finanțări pentru adaptarea la versiunea curentă a Ghidului Solicitantului
4. **Structura folderelor:** lista celor 7 foldere cu descriere scurtă (1 linie fiecare)
5. **Disclaimer:** Toate documentele sunt șabloane orientative. Nu constituie consiliere juridică sau financiară. Trebuie adaptate de profesioniști la cadrul legal și la Ghidul Solicitantului în vigoare la data depunerii.
6. **Licență:** `[TODO – de stabilit dacă e necesar]`
