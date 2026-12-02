# 06 — AVC aigu & Échelle de Cincinnati

> **Protocole** : **AVC aigu** (PICPSP p. 75–76) & **Échelle de dépistage de l'AVC – Cincinnati** (p. 32)  
> **Sources cours** : *Examens neurologiques (corrigé)* + *L'anamnèse*  
> **Objectif** : Dépister l'AVC d'occlusion des gros vaisseaux, **exclure l'hypoglycémie**, déterminer l'**admissibilité à la reperfusion cérébrale** et orienter vers un **CH désigné (préavis)**.

---

## 1. Tableau clinique & Échelle de Cincinnati (Score sur 3)

**Tableau clinique d'AVC aigu** : éléments apparus récemment — paralysie ou parésie, paresthésie, trouble du langage, confusion/agitation, perte d'équilibre/vertiges/ataxie, céphalée (intense et/ou subite), héminégligence.

| Test de Cincinnati | Normal | Anormal (Positif = 1 pt) |
| :--- | :--- | :--- |
| **1. Affaissement facial** *(sourire)* | Les deux côtés du visage bougent symétriquement | Un côté ne bouge pas / asymétrie |
| **2. Affaissement d'un bras** *(yeux fermés, paumes vers le haut, 10 s)* | Les deux bras restent immobiles ou bougent symétriquement | Un des deux bras descend comparativement à l'autre |
| **3. Parole** *(« Le ciel est bleu à Cincinnati »)* | Utilise les mots sans problème | Ne parle pas, mots inappropriés ou prononciation anormale (dysarthrie/aphasie) |

> **Règles d'interprétation & Documentation** :
> - **Score ≥ 1 / 3 = Échelle de Cincinnati POSITIVE** (effectuée seulement si le patient est à **« A » ou « V »**).
> - Si **trouble de la parole isolé** : tenir compte du contexte clinique (intoxication, trouble connu de la parole) avant de déclarer le test positif.
> - **Documenter** : l'**heure exacte** du test, le score (`/3`) et les sphères atteintes (ex. *« Cincinnati positif 2/3 : dysarthrie et hémiplégie G »*), ainsi que l'**heure d'envoi du préavis au CH**.

---

## 2. Critères d'inclusion et d'exclusion — Admissibilité à la reperfusion cérébrale

**TOUTES les 5 indications suivantes doivent être présentes pour être admissible :**

| # | Critère d'inclusion obligatoire | Détails / Exclusions associées |
| :-: | :--- | :--- |
| **1** | **Clientèle adulte** | Pédiatrie = exclue de la trajectoire standard adulte |
| **2** | **Délai < 5 heures** entre le début/identification des S/S et l'arrivée au CH offrant la reperfusion | • Sauf particularités régionales.<br>• **Wake-up stroke / heure inconnue** : l'heure du début est considérée comme le **moment où les S/S ont été identifiés**. *(Attention : pour la thrombolyse à l'hôpital, on demande aussi l'heure « dernier moment vu normal », donc toujours la documenter à l'anamnèse !)* |
| **3** | **État de conscience « A » ou « V »** (AVPU) | Patient à « P » ou « U » = exclu |
| **4** | **Glycémie capillaire ≥ 3,0 mmol/L** | Toujours faire une glycémie d'emblée !<br>• Si **< 4,0 mmol/L** → appliquer protocole **Hypoglycémie**.<br>• Si demeure **< 3,0 mmol/L** → non admissible. |
| **5** | **Pas en soins de fin de vie ni niveau de soins D** | Se référer au protocole *Niveaux de soins* |

---

## Arbre décisionnel — Protocole AVC aigu

```mermaid
flowchart TD
    A["Tableau clinique d'AVC aigu (présent ou disparu/ICT)"] --> B["Glycémie capillaire STAT"]
    B -->|"< 4,0 mmol/L"| HYPO["Protocole Hypoglycémie (Fiche 07)"]
    HYPO -->|"Si déficit persiste après correction (≥ 3,0)"| C
    B -->|"≥ 4,0 mmol/L"| C{"État d'éveil « A » ou « V » ?"}
    C -->|Non| PIC_CHK["Vérifier signes ↑ PIC + voies resp. + transport urgent"]
    C -->|Oui| D["Effectuer Échelle de Cincinnati"]
    D --> E{"Cincinnati ≥ 1/3 ET<br/>5 critères d'admissibilité réunis ?<br/>(Adulte, < 5h, A-V, Glyc ≥ 3,0, pas soins fin de vie/D)"}
    E -->|Oui| F["Corridor AVC : Préavis CH désigné + Transport URGENT<br/>(Noter coordonnées d'un proche !)"]
    E -->|Non| G["Transport vers CH selon directives régionales<br/>(Ne pas négliger ICT = signe précurseur d'AVC !)"]

    F & G --> PIC{"Signes d'↑ de la PIC ?"}
    PIC -->|Oui| ELEV["• Élever tête civière à 30° (si pas d'hypotension)<br/>• Si intubé : viser ETCO₂ = 35 mmHg (sans hypoventiler)"]
```

---

## Impact de l'AVC sur les autres médicaments (Pièges d'examen)

| Médicament | Statut si AVC de novo (Cincinnati +) | Raison |
| :--- | :---: | :--- |
| **AAS (Aspirine)** | **CONTRE-INDIQUÉ** | Risque d'aggraver un **AVC hémorragique** (impossible à distinguer de l'ischémique sans TDM/scan cérébral) |
| **Nitroglycérine** | **CONTRE-INDIQUÉE** | Risque de chute de TA et de baisse de la perfusion cérébrale |
| **Ibuprofène (AINS)** | **CONTRE-INDIQUÉ** | Risque hémorragique |
| **CPAP** | **CONTRE-INDIQUÉE** (si signes ↑ PIC) | Augmente la pression intrathoracique et donc la PIC |
| **Médication PO (en général)** | **ÉVITER** si aphasie / dysarthrie / asymétrie faciale | Risque de trouble de déglutition et d'aspiration |

## Types d'AVC *(PowerPoint Examens neurologiques)*
- **AVC ischémique** (~80–85 %) : thrombus ou embole obstruant une artère cérébrale, ou hypoperfusion sévère.
- **AVC hémorragique** : rupture d'un vaisseau cérébral (moins fréquent, souvent céphalée subite intense).
- **ICT (Ischémie cérébrale transitoire)** : symptômes semblables à l'AVC qui se résorbent (souvent en quelques heures) → **signe précurseur majeur d'AVC futur**, consultation médicale essentielle.
