# Balastiera_Concept PRO INFRA Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Generate 16 files (1 YAML + 14 Markdown + 1 README) forming a complete PRO INFRA funding application template package for an energy-efficient sand and gravel pit on the Iza river, Maramureș.

**Architecture:** Flat file structure — one central YAML config as reference, standalone Markdown documents in 6 thematic folders. No cross-file rendering dependencies. All documents in Romanian with `[TODO]` / `[de completat]` placeholders for human completion.

**Tech Stack:** YAML, Markdown, Git

**Spec:** `docs/superpowers/specs/2026-03-18-balastiera-concept-pro-infra-design.md`

---

## File Map

All paths are relative to project root. Every file is new (greenfield).

| File | Responsibility |
|---|---|
| `config/project_config.yaml` | Central reference: all project parameters, equipment lists, energy data, CAPEX, financing, timeline |
| `01_Administrativ/01_Sinteza_proiect.md` | 3-page project summary |
| `01_Administrativ/02_Declaratii_angajamente.md` | 8 standard declarations template |
| `01_Administrativ/03_Checklist_documente.md` | 27-row document checklist |
| `02_Tehnic/01_Descriere_tehnica.md` | Technical description: before/after, equipment, EMS, PV |
| `02_Tehnic/02_Indicatori_tehnici.md` | Production indicators, CO₂ methodology |
| `02_Tehnic/03_Matrice_riscuri.md` | 14-risk matrix with mitigation |
| `03_Energie/01_Audit_energetic_schelet.md` | Energy audit skeleton |
| `03_Energie/02_Calcul_EUR_per_MWh.md` | EUR/MWh scoring indicator calculation |
| `03_Energie/03_Surse_regenerabile.md` | Renewables: PV sizing, cost, PPA, EMS integration |
| `04_Mediu/01_Cadru_reglementar.md` | Regulatory framework (Iza-specific) |
| `04_Mediu/02_Evaluare_impact_mediu.md` | EIA template (10 environmental factors + DNSH) |
| `05_Financiar/01_Buget_detaliat.md` | Detailed budget with eligible/non-eligible split |
| `05_Financiar/02_Analiza_cost_beneficiu.md` | Cost-benefit analysis, payback, 10-year projection |
| `06_Anexe/01_Lista_anexe.md` | 27-row annex tracking table |
| `06_Anexe/02_Scrisoare_intentie_clienti.md` | Letter of intent template |
| `README.md` | Repo overview, usage instructions, disclaimer |

## Formatting Rules (apply to ALL Markdown files)

Every `.md` file MUST start with:

```markdown
# [Document Title in Romanian]

**Proiect:** Balastiera_Concept
**Schema:** PRO INFRA — Fondul pentru Modernizare
**Versiune:** DRAFT v0.1 — [TODO – data actualizării]
```

Additional rules:
- `#` title, `##` major sections, `###` subsections. Max depth `####`.
- Pipe-delimited Markdown tables only (no HTML).
- `[TODO – descriere]` = needs expert input. `[de completat]` = needs data from consultant.
- All content in Romanian except YAML keys (snake_case, no diacritics).

---

## Task 1: Create folder structure and YAML config

**Files:**
- Create: `config/project_config.yaml`

This is the foundation file. All subsequent documents reference its values.

- [ ] **Step 1: Create all directories**

```bash
mkdir -p config 01_Administrativ 02_Tehnic 03_Energie 04_Mediu 05_Financiar 06_Anexe
```

- [ ] **Step 2: Write `config/project_config.yaml`**

Complete YAML file with ALL sections from spec Section 1:
- Header comment block
- `project_name`, `applicant_name`, `cui`, `nr_registru_comert`, `caen_code_primary`, `reprezentant_legal`
- `locatie:` block (judet, uat, zona, coordonate_gps, tip_proprietate, numar_cadastral, suprafata_exploatare_ha)
- `echipamente_existente:` list (4 items: excavator diesel, încărcător frontal diesel, stație sortare-concasare electrică veche, dumper diesel). Each with: denumire, tip_combustibil, putere_kw, consum_specific, ore_functionare_an, consum_anual_kwh, consum_anual_litri_motorina.
- `echipamente_noi:` list (4 items: excavator electric, încărcător frontal electric, stație sortare-concasare modernizată, benzi transportoare electrice). Same fields.
- `factori_conversie:` (factor_conversie_motorina_kwh_per_litru: 10.0, factor_emisii_motorina_kg_co2_per_litru: 2.67, factor_emisii_retea_electrica_kg_co2_per_kwh: 0.30)
- `consum_energetic:` (baseline_total_mwh_an: 2800, baseline_motorina_mwh_an: 1800, baseline_electricitate_mwh_an: 1000, post_project_total_mwh_an: 1600, post_project_motorina_mwh_an: 200, post_project_electricitate_mwh_an: 1400, economii_mwh_an: 1200)
- `preturi_energie:` (pret_electricitate_eur_kwh: 0.15, pret_motorina_eur_litru: 1.40, curs_eur_ron: 4.97)
- `capex:` (echipamente_noi_eur: 1500000, montaj_punere_functiune_eur: 150000, sistem_ems_eur: 80000, parc_fotovoltaic_eur: 120000, alte_cheltuieli_eligibile_eur: 50000, total_eligibil_eur: 1900000, cheltuieli_neeligibile_eur: 200000, total_proiect_eur: 2100000)
- `finantare:` (ajutor_solicitat_eur: 1500000, contributie_proprie_eur: 600000, tva_neeligibil_eur: 399000, intensitate_ajutor_percent: 79)
- `indicator_punctaj:` (indicator_eur_per_mwh: 1250, renewable_energy_share_percent: 11.25)
- `surse_regenerabile:` (tip_sursa, putere_instalata_kwp: 150, productie_estimata_kwh_an: 180000, procent_din_consum_total: 11.25, cost_instalare_eur: 120000, plus optional PPA fields)
- `timeline:` (data_start: "2026-Q4", data_finalizare: "2029-Q2", etape_majore list with 5-6 milestones)
- Every value has `# TODO: de actualizat cu date reale` comment

- [ ] **Step 3: Verify YAML is valid**

```bash
python3 -c "import yaml; yaml.safe_load(open('config/project_config.yaml'))" && echo "YAML valid"
```

Expected: `YAML valid`

- [ ] **Step 4: Commit**

```bash
git add config/project_config.yaml
git commit -m "feat: add project config YAML with placeholder data"
```

---

## Task 2: Administrative — Project Summary

**Files:**
- Create: `01_Administrativ/01_Sinteza_proiect.md`

- [ ] **Step 1: Write the file**

Content per spec Section 2, `01_Sinteza_proiect.md`:
1. Metadata header (Proiect, Schema, Versiune)
2. `## 1. Date solicitant` — bullet list: Denumire, CUI, CAEN, Sediu social, Reprezentant legal — all `[de completat]`
3. `## 2. Descrierea proiectului` — 2-3 paragraphs describing the Iza valley gravel pit, electrification investment, EMS, modernization. Reference PRO INFRA generically.
4. `## 3. Obiective` — bulleted list: reduce consum energie cu [de completat]%, electrificare echipamente extracție/sortare, instalare EMS, integrare surse regenerabile (parc PV on-site)
5. `## 4. Indicatori cheie` — table:

| Indicator | Valoare estimată | Unitate |
|---|---|---|
| Economii energie | [de completat] | MWh/an |
| Indicator EUR/MWh | [de completat] | EUR/MWh |
| Reducere emisii CO₂ | [de completat] | t CO₂/an |
| Procent surse regenerabile | [de completat] | % |

6. `## 5. Buget și finanțare` — summary table: Total proiect, Total eligibil, Ajutor solicitat, Contribuție proprie
7. `## 6. Calendar` — milestone table with 5-6 entries referencing timeline from config
8. `## 7. Conformitate DNSH` — paragraph on Do No Significant Harm alignment with `[TODO – de dezvoltat dacă Ghidul Solicitantului solicită evaluare DNSH explicită]`

Target length: ~3 pages when rendered.

- [ ] **Step 2: Verify structure**

```bash
grep -c "^## " 01_Administrativ/01_Sinteza_proiect.md
```

Expected: `7` (seven H2 sections)

- [ ] **Step 3: Commit**

```bash
git add 01_Administrativ/01_Sinteza_proiect.md
git commit -m "feat: add project summary template (Sinteza proiect)"
```

---

## Task 3: Administrative — Declarations & Checklist

**Files:**
- Create: `01_Administrativ/02_Declaratii_angajamente.md`
- Create: `01_Administrativ/03_Checklist_documente.md`

- [ ] **Step 1: Write `02_Declaratii_angajamente.md`**

Content per spec Section 2:
1. Metadata header
2. `## Introducere` — one paragraph explaining these are template declarations
3. `## Declarații` — 8 numbered subsections (`### Declarația 1:` through `### Declarația 8:`):
   1. Eligibilitate (nu se află în dificultate, fără condamnări penale)
   2. Lipsa datoriilor la bugetul de stat
   3. Conformitate ajutor de stat (fără dublă finanțare, reguli de cumul)
   4. Angajament de conformitate cu legislația de mediu
   5. Egalitate de șanse și nediscriminare
   6. Exactitatea datelor
   7. Angajament menținere investiție pe perioada minimă
   8. Angajament DNSH — investiția nu aduce prejudicii semnificative obiectivelor de mediu

Each declaration: generic legal-sounding paragraph in Romanian + `[TODO – de adaptat la modelul oficial din Ghidul Solicitantului]`

4. `## Semnătură` — signature block template

- [ ] **Step 2: Write `03_Checklist_documente.md`**

Content per spec Section 2:
1. Metadata header
2. `## Instrucțiuni` — one paragraph explaining how to use the checklist
3. `## Checklist documente` — pipe-delimited table with columns: `Nr. crt. | Document | Obligatoriu/Opțional | Status | Observații`
4. Exactly 27 rows as listed in spec (lines 190-216)
5. `## Note` — `[TODO – de verificat cu checklist-ul oficial din Ghidul Solicitantului, versiunea în vigoare la data depunerii]`

- [ ] **Step 3: Verify row count**

```bash
grep -c "^|" 01_Administrativ/03_Checklist_documente.md
```

Expected: `29` (27 data rows + 1 header + 1 separator)

- [ ] **Step 4: Commit**

```bash
git add 01_Administrativ/02_Declaratii_angajamente.md 01_Administrativ/03_Checklist_documente.md
git commit -m "feat: add declarations template and document checklist"
```

---

## Task 4: Technical — Description

**Files:**
- Create: `02_Tehnic/01_Descriere_tehnica.md`

- [ ] **Step 1: Write the file**

Content per spec Section 3, `01_Descriere_tehnica.md`:
1. Metadata header
2. `## 1. Locație și context` — 2-3 paragraphs: Valea Izei location, proximity to DN18, Săcel–Sighetu Marmației corridor, role in supply chain for drumuri/poduri/lucrări hidrotehnice in Maramureș
3. `## 2. Flux tehnologic actual (situația „before")` — narrative description: excavare cu excavator diesel, încărcare cu încărcător frontal diesel, sortare-concasare cu stație electrică veche, transport intern cu dumpere diesel. Profil energetic dominat de motorină.
4. `## 3. Flux tehnologic propus (situația „after")` — narrative: excavator electric/hybrid, încărcător frontal electric, linie sortare-concasare modernizată cu eficiență ridicată, benzi transportoare electrice înlocuind dumperele, totul integrat cu EMS
5. `## 4. Comparativ echipamente existente vs. noi` — table:

| Nr. | Echipament | Situația actuală | Situația propusă | Combustibil actual | Combustibil nou | Putere actuală (kW) | Putere nouă (kW) | Consum anual actual (MWh) | Consum anual nou (MWh) |
|---|---|---|---|---|---|---|---|---|---|

4 rows matching the equipment from config YAML, with `[de completat]` for values.

6. `## 5. Sistem de management al energiei (EMS)` — 2-3 paragraphs: monitorizare consum în timp real per echipament, optimizare automată sarcini, integrare producție PV, dashboard raportare conformitate PRO INFRA
7. `## 6. Integrarea sursei regenerabile` — 1-2 paragraphs: how on-site PV feeds into electrical system, contorizare separată, EMS gestionează autoconsum vs. export rețea

- [ ] **Step 2: Verify structure**

```bash
grep -c "^## " 02_Tehnic/01_Descriere_tehnica.md
```

Expected: `6` (six H2 sections)

- [ ] **Step 3: Commit**

```bash
git add 02_Tehnic/01_Descriere_tehnica.md
git commit -m "feat: add technical description template (before/after, EMS, PV)"
```

---

## Task 5: Technical — Indicators & Risk Matrix

**Files:**
- Create: `02_Tehnic/02_Indicatori_tehnici.md`
- Create: `02_Tehnic/03_Matrice_riscuri.md`

- [ ] **Step 1: Write `02_Indicatori_tehnici.md`**

Content per spec Section 3:
1. Metadata header
2. `## 1. Indicatori comparativi înainte/după proiect` — table:

| Indicator | Înainte de proiect | După proiect | Diferență | Unitate |
|---|---|---|---|---|
| Capacitate producție | [de completat] | [de completat] | — | t/oră |
| Producție anuală | [de completat] | [de completat] | — | t/an |
| Consum specific energie | [de completat] | [de completat] | -[de completat]% | kWh/t |
| Consum total energie | [de completat] | [de completat] | -[de completat] | MWh/an |
| Emisii CO₂ | [de completat] | [de completat] | -[de completat] | t CO₂/an |

3. `## 2. Sorturi de agregate produse` — table:

| Sort | Granulație (mm) | Producție estimată (t/an) | Utilizare principală |
|---|---|---|---|
| Sort 0-4 | 0–4 | [de completat] | Mortare, tencuieli |
| Sort 4-8 | 4–8 | [de completat] | Betoane, asfalt |
| Sort 8-16 | 8–16 | [de completat] | Betoane, fundații drumuri |
| Sort 16-32 | 16–32 | [de completat] | Balastare căi ferate, fundații |
| Balast | 32–63 | [de completat] | Infrastructură grea |

4. `## 3. Metodologie calcul emisii CO₂` — explain formula using factors from config: `CO₂_baseline = litri_motorina × 2.67 + kWh_electricitate × 0.30` (result in kg CO₂/an; divide by 1000 for t CO₂/an). Same for post-project. Difference = reduction in t CO₂/an.

- [ ] **Step 2: Write `03_Matrice_riscuri.md`**

Content per spec Section 3:
1. Metadata header
2. `## Legendă` — explain S/M/R scale for Probabilitate and Impact, explain Nivel calculation
3. `## Matrice de riscuri` — table with 14 rows exactly as in spec (lines 241-261):

| Nr. | Risc | Categorie | Probabilitate | Impact | Nivel | Măsuri de mitigare |
|---|---|---|---|---|---|---|

14 rows covering Tehnic (4), Mediu (4), Financiar (3), Implementare (3).

- [ ] **Step 3: Verify risk count**

```bash
grep -c "^|" 02_Tehnic/03_Matrice_riscuri.md
```

Expected: `16` (14 data rows + 1 header + 1 separator)

- [ ] **Step 4: Commit**

```bash
git add 02_Tehnic/02_Indicatori_tehnici.md 02_Tehnic/03_Matrice_riscuri.md
git commit -m "feat: add production indicators, CO2 methodology, and risk matrix"
```

---

## Task 6: Energy — Audit Skeleton

**Files:**
- Create: `03_Energie/01_Audit_energetic_schelet.md`

- [ ] **Step 1: Write the file**

Content per spec Section 4, `01_Audit_energetic_schelet.md`:
1. Metadata header
2. `## 1. Obiectul auditului` — identify installation (Balastiera Concept, Valea Izei, Maramureș), perimeter of analysis, reference period `[de completat]`
3. `## 2. Metodologie` — generic reference to energy efficiency legislation. State conversion factors used (from config): diesel 10.0 kWh/l. Calculation approach: compare measured/estimated baseline vs. projected post-project. `[TODO – completat de auditor energetic autorizat ANRE]`
4. `## 3. Situația de referință (baseline)` — structured by source:

### 3.1 Motorină
Table: echipament | litri/an | factor conversie | MWh/an — for each diesel equipment item. Subtotal.

### 3.2 Electricitate
Table: echipament | kWh/an | MWh/an — for each electric equipment. Subtotal.

### 3.3 Total consum referință
Summary line: `Total baseline: [de completat] MWh/an`

5. `## 4. Scenariul cu proiect` — same structure as section 3 but with new equipment, drastically reduced diesel, increased but efficient electricity
6. `## 5. Calculul economiilor de energie` — `Economii = Baseline total - Post-proiect total = [de completat] MWh/an`
7. `## 6. Calculul reducerii emisiilor CO₂` — using factors from config. Table showing baseline CO₂ and post-project CO₂, difference = reduction in t CO₂/an
8. `## 7. Conversie EUR/MWh` — brief paragraph referencing the dedicated calculation in `03_Energie/02_Calcul_EUR_per_MWh.md`
9. `## 8. Concluzii și recomandări` — template paragraph for auditor to fill in
10. `## Notă importantă` — bold disclaimer at end: this is a skeleton for completion by an authorized ANRE energy auditor (`auditor energetic autorizat ANRE`). Not a valid audit.

- [ ] **Step 2: Verify structure**

```bash
grep -c "^## " 03_Energie/01_Audit_energetic_schelet.md
```

Expected: `9` (8 numbered sections + 1 Notă importantă)

- [ ] **Step 3: Commit**

```bash
git add 03_Energie/01_Audit_energetic_schelet.md
git commit -m "feat: add energy audit skeleton template"
```

---

## Task 7: Energy — EUR/MWh Calculation & Renewables

**Files:**
- Create: `03_Energie/02_Calcul_EUR_per_MWh.md`
- Create: `03_Energie/03_Surse_regenerabile.md`

- [ ] **Step 1: Write `02_Calcul_EUR_per_MWh.md`**

Content per spec Section 4:
1. Metadata header
2. `## Importanța acestui indicator` — bold text: this indicator determines 90% of the competitive score. Lower EUR/MWh = better ranking. `[TODO – de confirmat formula exactă cu Ghidul Solicitantului]`
3. `## 1. Formula de calcul` — explain: `Indicator = Ajutor solicitat (EUR) / Economii de energie (MWh/an)`. Projects ranked ascending. Example: 1,500,000 EUR / 1,200 MWh/an = 1,250 EUR/MWh.
4. `## 2. Tabel de calcul` — table:

| Parametru | Valoare | Unitate | Sursa |
|---|---|---|---|
| Consum referință | [de completat] | MWh/an | Audit energetic |
| Consum după proiect | [de completat] | MWh/an | Audit energetic |
| **Economii energie** | **[de completat]** | **MWh/an** | **Calculat** |
| Ajutor solicitat | [de completat] | EUR | Buget |
| **Indicator EUR/MWh** | **[de completat]** | **EUR/MWh** | **Calculat** |

5. `## 3. Strategii de optimizare` — bulleted guidance:
   - Maximizați înlocuirea echipamentelor diesel (conținut energetic ridicat per litru → economii MWh mari)
   - Minimizați ajutorul solicitat — co-finanțați mai mult dacă e posibil
   - Includeți toate economiile legitime: optimizare EMS, reducere timpi de mers în gol, transport bandă vs. dumper
   - Atenție: economiile trebuie să fie demonstrabile și verificabile de auditor

6. `## 4. Analiză de sensibilitate` — table:

| Scenariu | Ajutor (EUR) | Economii (MWh/an) | Indicator (EUR/MWh) |
|---|---|---|---|
| Bază | 1,500,000 | 1,200 | 1,250 |
| Ajutor -10% | 1,350,000 | 1,200 | 1,125 |
| Ajutor +10% | 1,650,000 | 1,200 | 1,375 |
| Economii -10% | 1,500,000 | 1,080 | 1,389 |
| Economii +10% | 1,500,000 | 1,320 | 1,136 |

- [ ] **Step 2: Write `03_Surse_regenerabile.md`**

Content per spec Section 4:
1. Metadata header
2. `## Importanța surselor regenerabile` — text: 10% of scoring, must justify renewable share `[TODO – de confirmat cu Ghidul Solicitantului]`
3. `## 1. Opțiuni surse regenerabile` — 3 options described: (a) PV on-site, (b) PPA certificat, (c) mixt
4. `## 2. Dimensionare parc fotovoltaic on-site` — step-by-step calculation:
   - Consum estimat post-proiect: [de completat] kWh/an
   - Procent țintă regenerabil: [de completat]%
   - Producție PV necesară: consum × procent = [de completat] kWh/an
   - Iradiație Maramureș: ~1,050–1,150 kWh/m²/an (înclinare optimă)
   - Putere necesară: producție / iradiație = ~150 kWp (placeholder)
   - Suprafață necesară: ~150 kWp × 7 m²/kWp = ~1,050 m²

5. `## 3. Cost estimativ parc PV` — table:

| Componentă | Cost estimat (EUR) | Observații |
|---|---|---|
| Panouri fotovoltaice | [de completat] | ~350-450 EUR/kWp |
| Invertoare | [de completat] | ~80-120 EUR/kWp |
| Structură montaj (sol) | [de completat] | ~60-100 EUR/kWp |
| Cablare și protecții | [de completat] | ~40-60 EUR/kWp |
| Racordare la rețea | [de completat] | Variabil |
| Punere în funcțiune | [de completat] | — |
| **TOTAL** | **[de completat]** | **~700–1,000 EUR/kWp** |

6. `## 4. Integrare cu EMS` — how EMS monitors PV production, optimizes self-consumption, manages surplus, reports renewable share
7. `## 5. Alternativă/complement PPA` — template for PPA: furnizor, preț, durată, certificare (garanții de origine), volum contractat
8. `## 6. Justificarea procentului de energie din surse regenerabile` — formula: `% renovabil = (producție PV on-site + energie din PPA certificat) / consum total post-proiect × 100`. `[TODO – de confirmat metoda de calcul]`
9. `## 7. Documente justificative necesare` — bulleted list: ofertă PV, studiu fezabilitate PV, draft PPA, certificate garanții de origine

- [ ] **Step 3: Verify structure**

```bash
grep -c "^## " 03_Energie/02_Calcul_EUR_per_MWh.md && grep -c "^## " 03_Energie/03_Surse_regenerabile.md
```

Expected: `5` then `8` (EUR/MWh has 1 intro + 4 numbered sections; Renewables has 1 intro + 7 numbered sections)

- [ ] **Step 4: Commit**

```bash
git add 03_Energie/02_Calcul_EUR_per_MWh.md 03_Energie/03_Surse_regenerabile.md
git commit -m "feat: add EUR/MWh indicator calculation and renewables template"
```

---

## Task 8: Environmental — Regulatory Framework & EIA

**Files:**
- Create: `04_Mediu/01_Cadru_reglementar.md`
- Create: `04_Mediu/02_Evaluare_impact_mediu.md`

- [ ] **Step 1: Write `01_Cadru_reglementar.md`**

Content per spec Section 5:
1. Metadata header
2. `## 1. Acte de reglementare necesare` — table:

| Nr. | Act de reglementare | Autoritate emitentă | Termen estimat | Status |
|---|---|---|---|---|
| 1 | Acord/Autorizație de mediu | APM Maramureș | [de completat] | [de completat] |
| 2 | Aviz de gospodărire a apelor | SGA Maramureș / ABA Someș-Tisa | [de completat] | [de completat] |
| 3 | Licență de exploatare | ANRM | [de completat] | [de completat] |
| 4 | Autorizație de construire | Primăria UAT [de completat] | [de completat] | [de completat] |
| 5 | Certificat de urbanism | CJ Maramureș / Primăria [de completat] | [de completat] | [de completat] |
| 6 | Plan de refacere a mediului | APM Maramureș | [de completat] | [de completat] |

Each row: `[TODO – de verificat cerințe actuale și termene]`

3. `## 2. Particularități Valea Izei` — 4 subsections:
   - Proximitate față de situri UNESCO (bisericile de lemn) — evaluare distanță, impact vizual
   - Zonare PUG/PATZ Maramureș — compatibilitate cu destinația terenului
   - Regim hidrologic montan (viituri) — cerințe speciale ABA Someș-Tisa
   - Ihtiofaună protejată — posibilă evaluare adecvată Natura 2000

4. `## 3. Cadru legislativ general` — bulleted list:
   - Protecția mediului `[TODO – referință lege cadru]`
   - Gospodărirea apelor `[TODO – referință lege cadru]`
   - Resursele minerale `[TODO – referință lege cadru]`
   - Eficiența energetică `[TODO – referință lege cadru]`
   - Ajutorul de stat / Fondul pentru Modernizare `[TODO – referință Ordinul MTI]`

- [ ] **Step 2: Write `02_Evaluare_impact_mediu.md`**

Content per spec Section 5. 10 sections by environmental factor:
1. Metadata header
2. `## Introducere` — this is a template for EIA structure, to be completed by environmental consultant
3. `## 1. Apă` — impact: turbiditate, modificare curs, nivel freatic, ape uzate spălare. Măsuri: bazin decantare, recirculare apă, monitorizare amonte/aval.
4. `## 2. Aer` — praf sortare/manipulare, emisii echipamente (reduse prin electrificare). Măsuri: stropire drumuri, capotare benzi, filtre.
5. `## 3. Sol` — excavare, depozitare steril, risc scurgeri (redus prin electrificare). Măsuri: impermeabilizare, plan gestionare steril.
6. `## 4. Biodiversitate` — ihtiofaună Iza, vegetație ripariană, faună terestră. Măsuri: restricții sezoniere (reproducere pești), coridor ecologic, plantare compensatorie.
7. `## 5. Peisaj și patrimoniu cultural` — impact vizual Valea Izei. Măsuri: profilare taluzuri, ecranare vegetală, limitare înălțime instalații.
8. `## 6. Zgomot și vibrații` — impact localități adiacente. Măsuri: program diurn, echipamente electrice (silențioase), monitorizare nivel zgomot.
9. `## 7. Trafic` — camioane pe drumuri locale. Măsuri: traseu agreat, limitare tonaj/oră, întreținere drum acces.
10. `## 8. Plan de refacere a mediului` — reprofilare teren, reintegrare peisagistică, posibil lac piscicol/recreativ, plantare.
11. `## 9. Plan de monitorizare` — table:

| Parametru | Metodă | Frecvență | Punct prelevare | Responsabil |
|---|---|---|---|---|
| Calitate apă | Analize laborator | Trimestrial | Amonte + aval Iza | [de completat] |
| Calitate aer (PM10) | Măsurători | Lunar | Limita perimetrului | [de completat] |
| Nivel zgomot | Măsurători dB(A) | Trimestrial | Cea mai apropiată locuință | [de completat] |

12. `## 10. Conformitate DNSH` — paragraph on alignment with 6 DNSH objectives. `[TODO – de dezvoltat dacă Ghidul Solicitantului solicită evaluare DNSH separată]`

Each section includes `[TODO – de completat cu date specifice din studiul de impact]`.

- [ ] **Step 3: Verify structure**

```bash
grep -c "^## " 04_Mediu/02_Evaluare_impact_mediu.md
```

Expected: `11` (1 Introducere + 10 numbered sections)

- [ ] **Step 4: Commit**

```bash
git add 04_Mediu/01_Cadru_reglementar.md 04_Mediu/02_Evaluare_impact_mediu.md
git commit -m "feat: add regulatory framework and EIA template (Iza-specific)"
```

---

## Task 9: Financial — Budget & Cost-Benefit

**Files:**
- Create: `05_Financiar/01_Buget_detaliat.md`
- Create: `05_Financiar/02_Analiza_cost_beneficiu.md`

- [ ] **Step 1: Write `01_Buget_detaliat.md`**

Content per spec Section 6:
1. Metadata header
2. `## 1. Cheltuieli eligibile` — table:

| Nr. | Categorie | Descriere | Valoare (EUR) | Observații |
|---|---|---|---|---|
| 1 | Echipamente extracție | Excavator electric/hybrid | [de completat] | Conform ofertă furnizor |
| 2 | Echipamente încărcare | Încărcător frontal electric | [de completat] | Conform ofertă furnizor |
| 3 | Linie sortare-concasare | Stație modernizată, eficiență energetică | [de completat] | Conform ofertă furnizor |
| 4 | Transport intern | Benzi transportoare electrice | [de completat] | Înlocuiesc dumpere diesel |
| 5 | Sistem EMS | Hardware + software monitorizare | [de completat] | Senzori, PLC, dashboard |
| 6 | Parc fotovoltaic | Panouri, invertoare, montaj | [de completat] | Conform dimensionare 03_Energie |
| 7 | Montaj și PIF | Punere în funcțiune echipamente | [de completat] | — |
| | **TOTAL ELIGIBIL** | | **[de completat]** | |

3. `## 2. Cheltuieli neeligibile` — table:

| Nr. | Categorie | Valoare (EUR) | Notă |
|---|---|---|---|
| 1 | Construcții civile | [de completat] | Neeligibil conform schemei |
| 2 | Proiectare și inginerie | [de completat] | Neeligibil |
| 3 | Consultanță | [de completat] | Neeligibil |
| 4 | TVA (dacă e recuperabil) | [de completat] | Neeligibil |
| | **TOTAL NEELIGIBIL** | **[de completat]** | |

4. `## 3. Sumar finanțare` — table:

| Element | Valoare (EUR) |
|---|---|
| Total proiect | [de completat] |
| Total eligibil | [de completat] |
| Ajutor de stat solicitat | [de completat] |
| Contribuție proprie (eligibil) | [de completat] |
| Contribuție proprie (neeligibil) | [de completat] |
| Intensitate ajutor (%) | [de completat] |

5. `## Note` — `[TODO – de verificat plafoane maxime și intensitate maximă admisă conform schemei PRO INFRA în vigoare la data depunerii]`

- [ ] **Step 2: Write `02_Analiza_cost_beneficiu.md`**

Content per spec Section 6:
1. Metadata header
2. `## 1. CAPEX total` — reference to budget document, summary line
3. `## 2. Economii anuale de energie` — table:

| Sursă economie | Economie (MWh/an) | Preț unitar (EUR/MWh) | Economie anuală (EUR) |
|---|---|---|---|
| Reducere consum motorină | [de completat] | [de completat] | [de completat] |
| Eficientizare consum electric | [de completat] | [de completat] | [de completat] |
| **TOTAL** | **[de completat]** | — | **[de completat]** |

4. `## 3. Perioadă de recuperare (payback)` — two lines:
   - Fără ajutor: CAPEX total / economii anuale = [de completat] ani
   - Cu ajutor: (CAPEX - ajutor) / economii anuale = [de completat] ani
5. `## 4. Venituri suplimentare PV` — avoided cost or feed-in value paragraph
6. `## 5. Analiză pe 10 ani` — year-by-year table:

| An | Investiție (EUR) | Economii anuale (EUR) | Economii cumulate (EUR) | Flux net fără ajutor (EUR) | Flux net cu ajutor (EUR) |
|---|---|---|---|---|---|

10 rows + totals. Year 0 = investment. Years 1-10 = annual savings.

7. `## 6. Riscuri de preț` — paragraph on ±20% sensitivity for electricity and diesel prices, EUR/RON risk
8. `## 7. Concluzie` — template: proiectul este viabil cu/fără ajutor de stat, ajutorul accelerează recuperarea investiției de la [de completat] la [de completat] ani

- [ ] **Step 3: Verify structure**

```bash
grep -c "^## " 05_Financiar/01_Buget_detaliat.md && grep -c "^## " 05_Financiar/02_Analiza_cost_beneficiu.md
```

Expected: `4` then `7` (Budget: 3 sections + Note; CBA: 7 sections)

- [ ] **Step 4: Commit**

```bash
git add 05_Financiar/01_Buget_detaliat.md 05_Financiar/02_Analiza_cost_beneficiu.md
git commit -m "feat: add detailed budget and cost-benefit analysis templates"
```

---

## Task 10: Annexes & README

**Files:**
- Create: `06_Anexe/01_Lista_anexe.md`
- Create: `06_Anexe/02_Scrisoare_intentie_clienti.md`
- Create: `README.md`

- [ ] **Step 1: Write `01_Lista_anexe.md`**

Content per spec Section 7:
1. Metadata header
2. `## Instrucțiuni` — paragraph explaining this tracks annex preparation status
3. `## Lista anexe` — table:

| Nr. | Anexă | Tip document | Responsabil | Status |
|---|---|---|---|---|

27 rows — same document list as checklist but oriented as annex tracking (who prepares each, current status).

- [ ] **Step 2: Write `02_Scrisoare_intentie_clienti.md`**

Content per spec Section 7:
1. Metadata header
2. `## Model scrisoare de intenție` — full letter template in Romanian:
   - Antet: date identificare client (denumire, CUI, sediu, reprezentant legal) — all `[de completat]`
   - Corp: „Prin prezenta, [denumire client], reprezentată legal prin [nume], confirmăm cunoașterea proiectului Balastiera_Concept și exprimăm interesul de a achiziționa agregate minerale (sort [de completat], cantitate estimată [de completat] t/an) produse de SC Balastiera Concept SRL, pentru utilizare în proiecte de infrastructură de transport din județul Maramureș."
   - Bloc semnătură: Reprezentant legal, Funcția, Semnătura, Ștampila, Data
3. `## Note` — `[TODO – personalizat per client; minim 2-3 scrisori recomandate]`

- [ ] **Step 3: Write `README.md`**

Content per spec Section 8:
1. `# Balastiera_Concept — Pachet documente PRO INFRA`
2. `## Ce este acest repo` — one paragraph
3. `## Cum se utilizează` — 4 bulleted steps (open config, open .md files, fill placeholders, consult lawyer)
4. `## Structura folderelor` — table with 7 folders and 1-line description each
5. `## Disclaimer` — bold paragraph: templates only, not legal/financial advice, must be adapted by professionals
6. `## Licență` — `[TODO – de stabilit dacă e necesar]`

- [ ] **Step 4: Commit**

```bash
git add 06_Anexe/01_Lista_anexe.md 06_Anexe/02_Scrisoare_intentie_clienti.md README.md
git commit -m "feat: add annex list, client letter template, and README"
```

---

## Task 11: Final verification

- [ ] **Step 1: Verify file count**

```bash
find . \( -name "*.yaml" -o -name "*.md" \) -not -path "./docs/*" -not -path "./.git/*" | wc -l
```

Expected: `16`

- [ ] **Step 2: Verify all files have metadata header**

```bash
for f in $(find . -name "*.md" -not -path "./docs/*" -not -path "./.git/*" -not -name "README.md"); do echo "=== $f ==="; head -5 "$f"; done
```

Expected: each file shows `# Title`, `**Proiect:** Balastiera_Concept`, `**Schema:** PRO INFRA`

- [ ] **Step 3: Verify YAML still valid**

```bash
python3 -c "import yaml; yaml.safe_load(open('config/project_config.yaml'))" && echo "YAML valid"
```

Expected: `YAML valid`

- [ ] **Step 4: Final commit (if any fixes needed)**

```bash
git status
```

If clean: done. If fixes needed: stage, commit with `fix:` prefix.
