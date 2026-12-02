# 03 — Salbutamol & Ipratropium (AtroventMD)

> **Protocole associé** : **Bronchoconstriction** (p. 79) + **Appréciation de la sévérité / PRAM** (p. 21, 24)  
> **Objectif** : Bronchodilatation rapide (β₂-agoniste) ± synergie anticholinergique dans les cas modérés à sévères.

---

## Tableau comparatif : Salbutamol vs Ipratropium

| Paramètre | Salbutamol | Ipratropium (AtroventMD) |
| :--- | :--- | :--- |
| **Classe** | Agoniste β₂ à courte action (bronchodilatateur) | Bronchodilatateur anticholinergique |
| **Inclusions** | • Tableau clinique de **bronchoconstriction**<br>• **ET âge ≥ 6 mois** | • Tableau clinique de **bronchoconstriction**<br>• **ET détresse ou insuffisance respiratoire** (tout âge ≥ 1 an)<br>• **OU score de PRAM ≥ 6** (pédiatrie ≥ 1 an) |
| **Exclusions / CI** | • Allergie au salbutamol<br>• **DVR en cours** (désobstruction voies resp.) | • Allergie à l'ipratropium (ou dérivés de l'atropine)<br>• **Glaucome non opéré** *(et âge < 1 an)* |
| **Présentation** | AD **100 µg/inh.** OU Nébules (1,25 ou 2,5 ou 5 mg) | Nébule **500 µg / 2 ml** |
| **Posologie** | **< 25 kg** : **2,5 mg** (Néb) ou **400 µg** (4 inh. AD)<br>**≥ 25 kg** : **5 mg** (Néb) ou **800 µg** (8 inh. AD) | **1 an à 11 ans** : **250 µg (1 ml)**<br>**≥ 12 ans** : **500 µg (2 ml)** |
| **Voie** | Nébulisation (6 L/min, vol. total **3–6 ml** avec NaCl/eau stérile) ou AD + tube d'espacement | **Nébulisation en concomitance avec le salbutamol** (jamais seul) |
| **Répétition** | • **Dyspnée / détresse** : **q 10 min** (après fin dose préc.)<br>• **Insuffisance respiratoire** : **en continu** (sans délai)<br>• **Maximum : 3 doses au total** | • **Détresse respiratoire** : **q 10 min**<br>• **Insuffisance respiratoire** : **en continu** (sans délai)<br>• **Maximum : 3 doses au total** |
| **Pharmacocinétique** | Début **15 min** (75 % à 5 min) \| Durée **3–6 h** | Début **5–15 min** \| Durée **1–2 h** |

---

## Arbre décisionnel — Protocole Bronchoconstriction

```mermaid
flowchart TD
    A["Difficulté respiratoire + tableau de bronchoconstriction<br/>(sibilances, muscles accessoires, exp. allongée, ↓ MV)"] --> B{"Vérifier Anaphylaxie ou Dyspnée laryngée ?"}
    B -->|"Anaphylaxie suspectée"| ANAPH["PRIORITÉ : Épinéphrine IM (Fiche 04)"]
    B -->|"Dyspnée laryngée (stridor)"| LARYN["PRIORITÉ : Épinéphrine Nébulisée (Fiche 04)"]
    B -->|"Bronchoconstriction pure"| C{"Âge ≥ 6 mois ?"}
    C -->|Non| O2["O₂ / Assistance ventilatoire PRN"]
    C -->|Oui| D{"Évaluer sévérité :<br/>Dyspnée vs Détresse vs Insuffisance"}

    D -->|"Dyspnée simple (et PRAM < 6)"| E["Salbutamol SEUL (AD ou Néb) q 10 min (max 3 doses)"]
    D -->|"Détresse resp. OU PRAM ≥ 6 (et ≥ 1 an)"| F["Salbutamol + Ipratropium (Néb 6 L/min) q 10 min (max 3 doses)<br/>Lunette nasale sous masque si SpO₂ basse"]
    D -->|"Insuffisance respiratoire"| G["Salbutamol + Ipratropium EN CONTINU (max 3 doses)<br/>+ Assistance ventilatoire (CPAP si A-V et sans CI)"]
    G --> H{"Asthmatique < 40 ans<br/>ET sans MCAS connue ?"}
    H -->|Oui| I["Épinéphrine IM (1 dose unique)<br/>Note : si détresse réfractaire = seul critère d'insuff.,<br/>attendre après 3 doses de Salbu/Ipra"]
```

---

## Échelle de PRAM (Pédiatrie ≥ 1 an) — Rappel rapide

| Signe | 0 | 1 | 2 | 3 |
| :--- | :---: | :---: | :---: | :---: |
| **SpO₂ (air ambiant)** | ≥ 95 % | 92–94 % | < 92 % | — |
| **Tirage sus-sternal** | Absent | — | Présent | — |
| **Contraction des scalènes** | Absent | — | Présent | — |
| **Entrée d'air (MV)** | Normale | Diminuée aux bases | Diminuée partout | Absente / minime |
| **Sibilances** | Absentes | Expiratoires | Insp. et exp. | Audibles sans stéthoscope / silence |

> **Seuil clé** : **PRAM ≥ 6** → Indication d'ajouter l'**Ipratropium** au Salbutamol !

---

## Particularités & Pièges d'examen

1. **Volume de nébulisation** : Toujours s'assurer d'un volume total entre **3 ml et 6 ml** (diluer avec NaCl ou eau stérile au besoin). Débit d'O₂ à **6 L/min** + **masque médical** pour le paramédic.
2. **Lunette nasale sous le masque** : Permise sous le masque de nébulisation si la SpO₂ n'atteint pas les cibles.
3. **Bronchoconstriction paradoxale à l'ipratropium** : Rare, survient généralement après la 1re dose → **ne pas répéter**.
4. **CPAP + Salbutamol** *(PowerPoint CPAP)* : La CPAP peut être utilisée en concomitance avec la nébulisation de salbutamol en cas de détresse/insuffisance respiratoire sévère (sujet A-V sans CI à la CPAP).
5. **Aérosol doseur vs Nébulisation** : Privilégier la **nébulisation** si détresse/insuffisance respiratoire, échec à l'AD, autres soins prioritaires ou évacuation.

## Effets indésirables
- **Salbutamol** : Céphalée, étourdissements, nervosité, tremblements, palpitations, tachycardie, crampes musculaires, nausées, sécheresse buccale.
- **Ipratropium** : Bouche sèche, goût métallique, céphalée, rhinite, glaucome, rétention urinaire.
