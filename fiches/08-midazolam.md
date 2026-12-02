# 08 — Midazolam (VersedMD)

> **Classe** : Benzodiazépine / anticonvulsivant *(contrôle réglementaire : entreposage, inventaire, utilisation-destruction)*  
> **Présentation** : Fiole **5 mg/ml** (favoriser fioles de 1 ml pour éviter les erreurs)  
> **Voies** : **IN** ou **IM**  
> **Pharmacocinétique** : **IN** → Début **5 min** \| Biodisp. 40–60 % \| Durée 30–60 min  |  **IM** → Début **5–15 min** \| Biodisp. > 90 % \| Durée 2–6 h  |  Demi-vie 2–6 h

---

## Critères d'inclusion et d'exclusion

| Catégorie | Critères PICPSP 2026 |
| :--- | :--- |
| **Inclusions** | • **Convulsions actives** de type **tonique ou tonico-clonique généralisées** *(état d'éveil à « U », ne répond pas aux stimuli)*<br>**ET l'un des deux critères suivants :**<br>  1. **Persistantes ≥ 5 minutes**<br>  **OU**<br>  2. **Répétitives** (peu importe la durée) **sans récupération complète de la conscience entre les épisodes** *(retour à l'état normal du patient)* |
| **Exclusions / Contre-indications** | • **Allergie au midazolam ou aux benzodiazépines** *(voir Appendice D : Xanax, Rivotril, Valium/Diastat, Ativan, etc.)*<br>• *(Pour voie IN)* : **pédiatrie < 6 mois**, congestion nasale, épistaxis ou vasoconstriction nasale → **utiliser voie IM** |

---

## Posologie (Attention à la règle des 70 ans !)

> **Règle d'exception (Appendice A)** : Pour le midazolam chez les patients **≥ 70 ans**, **l'ÂGE prime sur le poids et la taille** !

| Poids / Âge | Dose initiale | Volume (5 mg/ml) | Dose additionnelle (après 10 min) | Volume |
| :--- | :---: | :---: | :---: | :---: |
| **< 50 kg** *(tout âge)* | **0,2 mg/kg** *(max 10 mg)* | `0,04 ml/kg` | **0,1 mg/kg** *(max 5 mg)* | `0,02 ml/kg` |
| **≥ 50 kg ET < 70 ans** | **10 mg** | **2 ml** *(1 ml/narine si IN)* | **5 mg** | **1 ml** |
| **≥ 70 ans** *(peu importe poids ≥ 50 kg — absolue)* | **5 mg** | **1 ml** | **2,5 mg** | **0,5 ml** |

- **Répétition** : **1 seule répétition** possible, **10 minutes après la 1re dose**, si les conditions d'administration sont encore présentes (**maximum 2 doses au total**).
- **Récidive après résolution** : Si les conditions disparaissent (traitement cessé) puis récidivent → **recommencer depuis la dose initiale**.

---

## Arbre décisionnel — Protocole Convulsions

```mermaid
flowchart TD
    A["Patient en convulsions"] --> B["Protéger le patient, ne rien mettre en bouche,<br/>perméabilité VRS (techniques de base)"]
    B --> C{"Convulsions actives toniques ou<br/>tonico-cloniques généralisées (« U ») ?"}
    C -->|Non| D["Évaluer ACR (si convulsion brève !), syncope (< 20s),<br/>glycémie, fièvre, éclampsie"]
    C -->|Oui| E{"Persistantes ≥ 5 min OU<br/>répétitives sans récupération ?"}
    E -->|Non| F["Chronométrer, préparer matériel, glycémie capillaire<br/>(sans retarder midazolam/VRS)"]
    E -->|Oui| G{"Stimulateur du nerf vague ?"}
    G -->|Oui| VNS["Aimant 3 s devant boîtier, q 3 min (max 3×)<br/>(Ne pas laisser > 60 s ! Midazolam permis en concomitance)"]
    G -->|Non| H{"Benzo donné par un proche<br/>avant notre arrivée ?"}
    H -->|Oui| WAIT["Attendre délai de 10 min depuis la dose du proche<br/>avant la 1re dose de Midazolam"]
    H -->|Non| DOSE["Administrer Midazolam IN ou IM<br/>(< 70 ans ≥ 50 kg : 10 mg ; ≥ 70 ans : 5 mg ; < 50 kg : 0,2 mg/kg)"]
    WAIT --> DOSE
    DOSE --> I["Glycémie capillaire STAT (répéter q 15 min si persiste)<br/>Si < 4,0 → Protocole Hypoglycémie"]
    I --> J["Surveillance continue (FR, SpO₂, AVPU, Richmond q 10 min)<br/>Si arrêt des convulsions → prendre pouls (ACR ?)"]
    J --> K{"Toujours en convulsions<br/>10 min post-1re dose ?"}
    K -->|Oui| DOSE2["2e dose Midazolam (demi-dose : 5 mg / 2,5 mg / 0,1 mg/kg)<br/>MAX 2 DOSES AU TOTAL"]
    K -->|Non| L["Maintenir VRS de base jusqu'à 15 min post-arrêt<br/>(après 15 min, évaluer intubation si insuff. resp.)"]
```

---

## Particularités & Pièges d'examen

1. **Délai avec benzodiazépine des proches** (Diazepam/Diastat, Midazolam) : S'assurer qu'un délai de **10 minutes** s'est écoulé entre la dose des proches et la 1re dose du paramédic.
2. **Convulsion brève** : Toute convulsion brève doit être considérée comme un **ACR jusqu'à preuve du contraire** (dès l'arrêt des convulsions, vérifier le pouls !).
3. **Syncope convulsive** : Activité motrice de courte durée (**< 20 secondes**) avec prodrome typique.
4. **Voie IN — Limite de volume** : Max **1 ml/narine/dose** → pour une dose de 10 mg (**2 ml**), diviser obligatoirement **1 ml dans chaque narine** (et combler l'espace mort de l'atomiseur).
5. **Gestion des voies respiratoires** : Appliquer les techniques de base jusqu'à **15 minutes après l'arrêt des convulsions** suite au midazolam avant d'envisager l'intubation.
6. **Éclampsie** : Si grossesse ≥ 20 semaines ou post-partum ≤ 6 semaines → prise sériée de la TA après cessation des convulsions.

## Effets indésirables
Dépression respiratoire, sédation, somnolence, dépression du SNC, agitation, amnésie, confusion, hallucinations, bradycardie/tachycardie, hypo/hypertension, diplopie, vision brouillée, nausées/vomissements.
