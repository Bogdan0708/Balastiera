# Indicatori Tehnici de Producție

**Proiect:** Balastiera_Concept
**Schema:** PRO INFRA — Fondul pentru Modernizare
**Versiune:** DRAFT v0.1 — [TODO – data actualizării]

## 1. Indicatori comparativi înainte/după proiect

| Indicator | Înainte de proiect | După proiect | Diferență | Unitate |
|---|---|---|---|---|
| Capacitate producție | [de completat] | [de completat] | — | t/oră |
| Producție anuală | [de completat] | [de completat] | — | t/an |
| Consum specific energie | [de completat] | [de completat] | -[de completat]% | kWh/t |
| Consum total energie | [de completat] | [de completat] | -[de completat] | MWh/an |
| Emisii CO₂ | [de completat] | [de completat] | -[de completat] | t CO₂/an |

## 2. Sorturi de agregate produse

| Sort | Granulație (mm) | Producție estimată (t/an) | Utilizare principală |
|---|---|---|---|
| Sort 0-4 | 0–4 | [de completat] | Mortare, tencuieli |
| Sort 4-8 | 4–8 | [de completat] | Betoane, asfalt |
| Sort 8-16 | 8–16 | [de completat] | Betoane, fundații drumuri |
| Sort 16-32 | 16–32 | [de completat] | Balastare căi ferate, fundații |
| Balast | 32–63 | [de completat] | Infrastructură grea |

## 3. Metodologie calcul emisii CO₂

Calculul emisiilor de CO₂ se bazează pe factorii de emisie standard pentru motorină și electricitate. Formula utilizată este:

```
CO₂_baseline = litri_motorina × 2.67 + kWh_electricitate × 0.30
```

Rezultatul este exprimat în **kg CO₂/an**; pentru conversie în **t CO₂/an** se împarte la 1000.

Aceeași formulă se aplică și pentru scenariul post-proiect:

```
CO₂_postproiect = litri_motorina_nou × 2.67 + kWh_electricitate_nou × 0.30
```

**Reducerea emisiilor** se calculează ca diferența dintre valoarea de referință (baseline) și valoarea post-proiect:

```
Reducere_CO₂ = CO₂_baseline - CO₂_postproiect  [t CO₂/an]
```

Factorii de emisie utilizați:
- **Motorină:** 2.67 kg CO₂/litru
- **Electricitate:** 0.30 kg CO₂/kWh

Valorile exacte ale factorilor de emisie sunt definite în fișierul de configurare al proiectului (`config/`). [TODO – referință exactă la fișierul de configurare și versiunea factorilor de emisie utilizați]
