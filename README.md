# Synthèse Pharmacologie & Protocoles — PICPSP 2026 (Soins Médicaux)

> [!TIP]
> ## [LANCER LE MINI-TEST INTERACTIF (45 QUESTIONS)](https://mathiastardif2007.github.io/synthese-medicaments-picpsp/)
> **5 questions cliniques par médicament/protocole** — filtrage par thème, mode sprint (10 ou 20 questions), correction immédiate selon les critères du PICPSP 2026 :  
> **https://mathiastardif2007.github.io/synthese-medicaments-picpsp/**

> **Sources officielles** : *PICPSP 2026 (v2.0)* — Protocoles d'intervention clinique à l'usage des paramédics en soins primaires (MSSS) + présentations du cours (*181-A26-SF* & *181-A36-SF* : *Examens neurologiques*, *APP et soins primaires sujet conscient*, *Dispositif CPAP*, *Fiche de révision Anaphylaxie*, *Annexe I Midazolam*).

---

## Index des fiches synthèses

| # | Médicament / Protocole | Tableaux cliniques couverts | Fichier |
| :-: | :--- | :--- | :--- |
| 01 | **Nitroglycérine (NTG)** | Ischémie cardiaque probable, Dyspnée d'origine cardiaque (OAP + CPAP) | [01-nitroglycerine.md](./fiches/01-nitroglycerine.md) |
| 02 | **Acide acétylsalicylique (AAS)** | Ischémie cardiaque probable (présente ou disparue), IAMEST | [02-aas-aspirine.md](./fiches/02-aas-aspirine.md) |
| 03 | **Salbutamol & Ipratropium** | Bronchoconstriction (asthme, MPOC), score PRAM, nébulisation continue | [03-salbutamol-ipratropium.md](./fiches/03-salbutamol-ipratropium.md) |
| 04 | **Épinéphrine (IM & Nébulisée)** | Anaphylaxie, Bronchoconstriction sévère (< 40 ans), Dyspnée laryngée (stridor) | [04-epinephrines.md](./fiches/04-epinephrines.md) |
| 05 | **Naloxone (Narcan)** | Intoxication aux opioïdes (ordonnance vs rue), Fentanyl iatrogène, ACR | [05-naloxone.md](./fiches/05-naloxone.md) |
| 06 | **AVC aigu & Échelle de Cincinnati** | Dépistage AVC, admissibilité à la reperfusion cérébrale, gestion PIC | [06-avc-cincinnati.md](./fiches/06-avc-cincinnati.md) |
| 07 | **Glycémie : Sol. glucosée, Glucagon & Baqsimi** | Hypoglycémie (< 4,0 mmol/L), pompe à insuline, PO vs IN vs IM | [07-glycemie-glucagon-baqsimi-sol-gluc.md](./fiches/07-glycemie-glucagon-baqsimi-sol-gluc.md) |
| 08 | **Midazolam (Versed)** | Convulsions toniques / tonico-cloniques généralisées, stimulateur nerf vague | [08-midazolam.md](./fiches/08-midazolam.md) |
| 09 | **Acétaminophène, Ibuprofène, Fentanyl & Ondansétron** | Douleur aiguë (multimodale), État fébrile infectieux, Nausées/vomissements | [09-analgesie-fievre-nausees.md](./fiches/09-analgesie-fievre-nausees.md) |

---

## Arbre décisionnel global (A-B-C-D-E → Médicaments)

```mermaid
flowchart TD
    START["Appréciation clinique (A-V-P-U / ABCDE)"] --> B["B - Respiration"]
    START --> C["C - Circulation / Douleur thoracique"]
    START --> D["D - Neurologique / Métabolique"]
    START --> S["Systémique / Autres"]

    B --> B1["Stridor + ≥ 3 mois + détresse/insuff."] --> EPI_NEB["Épinéphrine NÉB 5 mg (unique)"]
    B --> B2["Bronchoconstriction (≥ 6 mois)"] --> SAL["Salbutamol Néb/AD"]
    B2 -->|"≥ 1 an + détresse/insuff. ou PRAM ≥ 6"| IPRA["+ Ipratropium (concomitant)"]
    B2 -->|"Insuff. resp. + asthmatique < 40 ans (sans MCAS)"| EPI_BR["+ Épinéphrine IM (unique)"]
    B --> B3["Dyspnée cardiaque (OAP) + TAS ≥ 160 + A-V"] --> NTG_B["Nitroglycérine SL + CPAP"]

    C --> C1["Ischémie cardiaque probable / IAMEST"] --> AAS["AAS 320 mg PO (croquer)"]
    C1 -->|"Symptômes actifs + ECG 12D fait"| NTG_C["Nitroglycérine 0,4 mg SL q 5 min"]

    D --> D1["Signes neuro / altération conscience"] --> GLY["Glycémie capillaire"]
    GLY -->|"< 4,0 mmol/L + capable PO"| SOL["Solution glucosée PO (≥ 15 g)"]
    GLY -->|"< 4,0 mmol/L + incapable PO ou échec 2x PO"| GLUC["Baqsimi 3 mg IN (≥ 4 ans) ou Glucagon IM"]
    D --> D2["Déficit neuro aigu + glycémie ≥ 3,0"] --> CINC["Cincinnati (≥ 1/3) + Admissibilité AVC (< 5 h)"]
    D --> D3["Convulsions généralisées ≥ 5 min ou répétitives"] --> MID["Midazolam IN/IM"]
    D --> D4["Intox opioïdes (P-U + bradypnée/hypovent.)"] --> NAL["Naloxone IM/IN"]

    S --> S1["Anaphylaxie (< 4 h ou biphasique < 24 h)"] --> EPI_AN["Épinéphrine IM (priorité absolue, q 5-10 min)"]
    S --> S2["Douleur aiguë / Fièvre ≥ 38 °C"] --> PAIN["Acétaminophène / Ibuprofène / Fentanyl"]
    S --> S3["Vomissements répétés (≥ 2) + ≥ 6 mois & ≥ 8 kg"] --> OND["Ondansétron PO"]
```

---

## Tableau maître comparatif des médicaments (PICPSP 2026)

| Médicament | Classe | Indications principales | Voie(s) | Dose adulte standard | Répétition & Max | Début d'action |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **AAS** | Antiplaquettaire | Ischémie cardiaque probable (présente/disparue) ou IAMEST | **PO** (croquer) | **320 mg** (4 × 80 mg) | Dose unique (aucune) | Pic 20–30 min |
| **Nitroglycérine** | Vasodilatateur / antiangineux | Ischémie cardiaque probable (active) ; Dyspnée cardiaque (TAS ≥ 160) | **SL / L** (vaporisateur) | **0,4 mg** (1 pulv.) | q 5 min ; max 4 doses sans amél. (ischémie) / illimité (OAP) | 1–5 min |
| **Salbutamol** | Agoniste β₂ courte action | Bronchoconstriction (≥ 6 mois) | **Néb** / **AD** | **5 mg** (Néb) / **800 µg** (8 inh.) | q 10 min (détresse) ou continu (insuff.) ; **max 3 doses** | 15 min (75 % à 5 min) |
| **Ipratropium** | Anticholinergique | Bronchoconstriction + détresse/insuff. ou PRAM ≥ 6 (≥ 1 an) | **Néb** (avec Salbutamol) | **500 µg** (2 ml) si ≥ 12 ans | q 10 min ou continu ; **max 3 doses** | 5–15 min |
| **Épinéphrine IM** | Amine sympathomimétique | Anaphylaxie ; Asthme sévère (< 40 ans, insuff. resp.) | **IM** (vaste externe) | **0,5 mg** (≥ 50 kg) | Anaphylaxie : q 5 min (détér.) / q 10 min (stagn.), **aucun max**. Asthme : **1 dose** | 5–10 min |
| **Épinéphrine Néb** | Amine sympathomimétique | Dyspnée laryngée avec stridor (≥ 3 mois + détresse/insuff.) | **Néb** (non diluée) | **5 mg** (5 ml) | Dose unique (aucune) | 1 min |
| **Naloxone** | Antagoniste opioïdes | Surdose opioïdes (P-U + bradypnée/hypovent.) ou post-Fentanyl | **IM** / **IN** (Narcan) | **0,4 mg** (Rx/Fentanyl) ou **0,8 mg** (rue) ; **2 mg** (4e dose / ACR) | q 3 min (3 doses puis 2 mg à la 4e) | IM < 2–5 min ; IN 8–13 min |
| **Sol. glucosée** | Glucides rapides | Hypoglycémie (< 4,0 mmol/L) + capable PO | **PO** | **≥ 15 g** (ex. Insta-Glucose 24 g, Dex4 15 g, 125 ml jus) | q 15 min (max 2 doses avant Glucagon) | Rapide |
| **Baqsimi / Glucagon** | Hormone hyperglycémiante | Hypoglycémie (< 4,0 mmol/L) + incapable PO ou échec 2× PO | **IN** (Baqsimi ≥ 4 ans) / **IM** | **3 mg IN** (Baqsimi) ou **1 mg IM** (≥ 25 kg) | 1 répétition après 15 min si indications présentes | 5–15 min |
| **Midazolam** | Benzodiazépine | Convulsions généralisées toniques/tonico-cloniques (≥ 5 min ou répétitives) | **IN** / **IM** | **10 mg** (< 70 ans) / **5 mg** (≥ 70 ans) | 1 répétition après 10 min (demi-dose) ; **max 2 doses** | IN 5 min ; IM 5–15 min |
| **Acétaminophène** | Analgésique / antipyrétique | Douleur (≥ 1/10) ou Fièvre (≥ 3 mois) | **PO** | **650 mg** (50–74 kg) / **975 mg** (≥ 75 kg) | Dose unique (aucune) | < 60 min |
| **Ibuprofène** | AINS | Douleur (≥ 4/10) ou Fièvre (≥ 6 mois et < 65 ans) | **PO** | **400 mg** (≥ 40 kg) | Dose unique (aucune) | 30–60 min |
| **Fentanyl** | Opioïde synthétique | Douleur sévère (≥ 7/10), Alerte (« A »), ≥ 4 ans | **IN** / **IM** | **1,5 µg/kg** (14–69 ans, max 100 µg) ; calcul MSSS | q 15 min (demi-dose), aucun max | 5–10 min |
| **Ondansétron** | Antiémétique | Vomissements répétés (≥ 2), ≥ 6 mois et ≥ 8 kg | **PO** (orodispersible) | **8 mg** (≥ 30 kg) | Dose unique (aucune) | 15–30 min |

---

## Règles transversales de l'Annexe I (PICPSP 2026)

1. **Poids > Taille > Âge** : le poids prime toujours (sauf **Midazolam ≥ 70 ans**, où l'âge prime !). Si le poids est inconnu, utiliser l'Appendice A (poids moyen selon la taille).
2. **Consentement explicite obligatoire** pour : **Acétaminophène, Ibuprofène, Ondansétron et Fentanyl** (conditions non vitales). Pour les autres molécules, obtenir le consentement lorsque possible.
3. **Voie Per Os (PO) — Critères d'exclusion** : agitation, confusion, altération de l'état de conscience, convulsions, ou trouble de déglutition envisagé (aphasie, dysarthrie, asymétrie faciale). **Dans le doute, ne jamais donner PO.**
4. **Voie Intramusculaire (IM)** :
   - Privilégier la voie IM à la voie IN chez les **< 6 mois**.
   - **Site prioritaire** : **vaste externe de la cuisse** (`< 1 an` : max 1 ml ; `1 an+ et < 25 kg` : max 2 ml ; `≥ 25 kg` : max 4 ml).
   - **Alternative** : **deltoïde** (`< 1 an` : **ne pas administrer** ; `1 an+` : max = 50 % du vaste externe).
   - Changer de site lors des doses subséquentes.
5. **Voie Intranasale (IN)** :
   - **Max 1 ml / narine / dose**. Si dose > 0,5 ml, diviser à parts égales dans les deux narines.
   - Combler l'**espace mort** de l'atomiseur nasal ou de l'aiguille lors de la préparation.
   - Contre-indiquée si congestion, épistaxis, vasoconstriction nasale ou âge < 6 mois (utiliser IM).
6. **Nébulisation** : débit à **6 L/min**, avec tube en T si outil A-V-P-U (sauf masque de poche). **Port du masque médical obligatoire** pour le paramédic.
7. **Communication au CH** : toujours documenter et communiquer explicitement les molécules, indications, heures d'administration (incluant doses subséquentes) et réponse au traitement.
