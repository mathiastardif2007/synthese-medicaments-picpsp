# 05 — Naloxone (NarcanMD)

> **Classe** : Antagoniste compétitif des opioïdes  
> **Présentation** : Fiole **1 mg/ml** (favoriser fioles de 2 ml) OU vaporisateur nasal **4 mg** (*NarcanMD Nasal Spray*, selon directives régionales)  
> **Voie** : **IM** (prioritaire) ou **IN**  
> **Pharmacocinétique** : **IM** → Début **< 2–5 min** \| Demi-vie 30–90 min \| Biodisp. 30–40 %  |  **IN** → Début **8–13 min** \| Demi-vie 120 min \| Biodisp. 15–20 %  |  **Durée** : 30–120 min *(diminue dès 30 min)*

---

## Critères d'inclusion et d'exclusion

| Catégorie | Intoxication aux opioïdes (tout âge) | Intoxication iatrogène (Fentanyl par le PSP / établissement) |
| :--- | :--- | :--- |
| **Inclusions (toutes requises)** | • **Intoxication aux opioïdes** (peu importe l'âge)<br>• **ET bradypnée entraînant une hypoventilation**<br>• **ET état d'éveil « P » ou « U »** | • **Administration de fentanyl par le PSP** (ou opioïde reçu en établissement avant transfert)<br>• **ET bradypnée entraînant une hypoventilation** **OU** **échelle de Richmond de -3 à -5** |
| **Exclusions / Contre-indications** | • **Anaphylaxie à la naloxone**<br>• **Apparition de convulsions durant le traitement**<br>• *(Protocole Intoxication p. 91)* : **Patient déjà intubé** *(sauf ACR ou hypotension)* | • **Anaphylaxie à la naloxone**<br>• **Apparition de convulsions durant le traitement**<br>• **Patient déjà intubé** *(sauf ACR ou hypotension)* |

---

## Posologie et protocole de répétition

| Contexte | Doses 1, 2 et 3 (q 3 min) | 4e dose (3 min après la 3e) | Règle si doses préalables (PI/PR/témoin) |
| :--- | :---: | :---: | :--- |
| **Fentanyl PSP** OU **Opioïdes d'ordonnance** *(prescrit, acheté en pharmacie, pris régulièrement)* | **0,4 mg (0,4 ml)** IM | **2 mg (2 ml)** IM | **Dans le doute** sur l'ordonnance → utiliser **0,8 mg** |
| **Intoxication aux opioïdes (autres situations / rue)** | **0,8 mg (0,8 ml)** IM | **2 mg (2 ml)** IM | Si patient a reçu **≥ 4 mg IN** avant arrivée → **2 mg IM q 3 min, max 3 doses** (incluant PI/PR). Sinon, protocole normal. |
| **Vaporisateur IN 4 mg** *(si modalité régionale)* | **4 mg IN** q 3 min | Max **3 doses** (incluant PI/PR) | — |
| **ACR (tout âge) avec suspicion opioïdes** | **2 mg IM** (ou 4 mg IN) **1 fois** | — | Administrer dès que possible **sans interrompre/retarder RCR + ventilation**, peu importe doses préalables |

---

## Arbre décisionnel — Intoxication aux opioïdes

```mermaid
flowchart TD
    A["Suspicion d'intoxication aux opioïdes<br/>(Myosis, ↓ FR, ↓ état conscience)"] --> B["Prendre glycémie capillaire si contexte<br/>(Si < 4,0 mmol/L → Protocole Hypoglycémie)"]
    B --> C{"Patient en ACR ?"}
    C -->|Oui| ACR["RCR + ventilation immédiate<br/>+ Naloxone 2 mg IM (ou 4 mg IN) sans retarder RCR"]
    C -->|Non| D{"Critères d'inclusion ?<br/>• P-U + bradypnée/hypoventilation<br/>• OU post-Fentanyl + (bradypnée OU Richmond -3 à -5)"}
    D -->|Non| MON["Surveillance + voies respiratoires + O₂ PRN"]
    D -->|Oui| E["Assistance ventilatoire (méthodes de base)<br/>pendant et jusqu'à 3 min post-naloxone"]
    E --> F{"Reçu ≥ 4 mg IN avant arrivée ?"}
    F -->|Oui| G["2 mg IM q 3 min (max 3 doses incluant PI/PR)"]
    F -->|Non| H{"Opioïde d'ordonnance régulier<br/>ou Fentanyl PSP ?"}
    H -->|Oui| I["0,4 mg IM q 3 min (×3) → puis 2 mg IM (4e dose)"]
    H -->|Non / Doute| J["0,8 mg IM q 3 min (×3) → puis 2 mg IM (4e dose)"]
```

---

## Particularités cliniques & Pièges d'examen

1. **Durée d'action courte (le piège du « rebond »)** : La naloxone diminue dès **30 minutes** (souvent plus courte que l'opioïde, ex. méthadone, timbres de fentanyl). **Si les conditions réapparaissent après ≥ 30 min, recommencer depuis la dose initiale.**
2. **Gestion des voies respiratoires / intubation** : Maintenir les méthodes de base **jusqu'à 3 minutes après la dernière dose** de naloxone ; après ce délai, évaluer l'intubation si l'insuffisance respiratoire persiste.
3. **Sevrage aigu** : L'approche prudente à **0,4 mg** pour les opioïdes d'ordonnance ou post-fentanyl vise à renverser la dépression respiratoire **sans provoquer un sevrage aigu** (agitation, vomissements, tachycardie).
4. **Timbres cutanés** : Toujours examiner la peau du patient ; retirer tout timbre (ex. fentanyl) avec des **gants** et l'apporter au CH.
5. **CAPQ (1-800-463-5060)** : Pertinent chez le patient stable lors d'intoxications non opioïdes.

## Effets indésirables
Agitation, convulsions, irritabilité, nervosité, tremblements, arythmies, HTA/hypotension, tachycardie, nausées/vomissements, diarrhée, douleur abdominale, œdème pulmonaire, congestion nasale (IN).
