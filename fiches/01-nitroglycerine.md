# 01 — Nitroglycérine (NTG)

> **Classe** : Vasodilatateur / antiangineux (nitrates)  
> **Présentation** : Vaporisateur buccal **0,4 mg/pulvérisation** (ou comprimés SL à dissolution rapide 0,3 mg en pénurie)  
> **Voie** : Sublinguale (SL) ou linguale (**éviter d'inhaler**)  
> **Pharmacocinétique** : Début **1–5 min** | Demi-vie **1–4 min** | Durée **10–30 min** | Métabolisme hépatique rapide | Élimination rénale

---

## Critères d'inclusion et d'exclusion (2 tableaux cliniques)

> **Règle d'or préalable** : **Ne jamais administrer de nitroglycérine avant l'obtention d'un ECG 12D de qualité acceptable** (sauf si impossible au chevet du patient).

| Critère | Tableau 1 : Ischémie cardiaque probable | Tableau 2 : Dyspnée d'origine cardiaque (OAP) |
| :--- | :--- | :--- |
| **Inclusions (toutes requises)** | • Tableau clinique d'**ischémie cardiaque probable ou présent** (symptômes actifs)<br>• Adulte (ou selon ECG 12D / tableau) | • Tableau clinique de **dyspnée d'origine cardiaque** (insuffisance cardiaque, crépitants bilatéraux, orthopnée, etc.)<br>• **TAS ≥ 160 mmHg**<br>• État d'éveil **« A » ou « V »** |
| **Exclusions / Contre-indications** | • Allergie aux nitrates<br>• **Chute cumulative de la TAS ≥ 30 mmHg** p/r à la valeur pré-1re dose<br>• **FC < 50 ou > 130 bpm**<br>• **TAS < 100 mmHg** (si FC 50–100 bpm)<br>• **TAS < 110 mmHg** (si FC 100–130 bpm)<br>• **Syncope**, **post-ACR**, porteur de **DAVG**<br>• Inhibiteur **PDE5 < 48 h** (Viagra, Cialis, Levitra, Revatio, Adcirca…)<br>• **Grossesse ou allaitement**<br>• **AVC de novo** (Cincinnati positive) | • Allergie aux nitrates<br>• Porteur de **DAVG**<br>• **FC < 50 bpm**<br>• Inhibiteur **PDE5 < 48 h** (fonction sexuelle ou HTP)<br>• **Grossesse ou allaitement**<br>• **AVC de novo** (Cincinnati positive)<br>• *(Protocole Dyspnée cardiaque)* : Tableau clinique d'**infection pulmonaire** (fièvre/frissons, expectorations jaunâtres/verdâtres, ATB récent) |
| **Posologie** | **0,4 mg** (1 pulvérisation) SL/L | **0,4 mg** (1 pulvérisation) SL/L |
| **Répétition** | **q 5 minutes** tant que conditions présentes.<br>**Cesser si 4 doses consécutives sans amélioration** des symptômes ischémiques. | **q 5 minutes** tant que conditions présentes (**TAS ≥ 160**, A-V).<br>**Aucun maximum.** |

---

## Arbre décisionnel (incluant concomitance Ischémie + OAP et CPAP)

```mermaid
flowchart TD
    A["Patient avec douleur thoracique et/ou dyspnée cardiaque"] --> B["ECG 12D de qualité acceptable (≤ 10 min)"]
    B --> C{"Contre-indications NTG ?<br/>(PDE5 < 48h, DAVG, Grossesse, Cincinnati+, Allergie, FC < 50)"}
    C -->|Oui| STOP["NE PAS administrer NTG"]
    C -->|Non| D{"Les 2 tableaux sont-ils<br/>présents simultanément ?"}

    D -->|"Oui (Ischémie + Dyspnée cardiaque + TAS ≥ 160)"| E["Prioriser protocole Dyspnée cardiaque<br/>(NTG 0,4 mg q 5 min + considérer CPAP si détresse)"]
    E -->|"Si TAS baisse < 160 mmHg mais ischémie persiste"| F["Basculer sur protocole Ischémie cardiaque<br/>(Valider FC 50-130, TAS ≥ 100/110, chute < 30 mmHg)"]

    D -->|"Non : Dyspnée cardiaque seule"| G{"TAS ≥ 160 mmHg et A-V ?"}
    G -->|Oui| H["NTG 0,4 mg SL q 5 min (aucun max) + CPAP si détresse"]
    G -->|Non| I["Pas de NTG ; CPAP si détresse respiratoire (si TAS ≥ 100, A-V)"]

    D -->|"Non : Ischémie cardiaque probable active"| J{"FC 50-130, TAS ≥ 100 (ou ≥ 110 si FC > 100),<br/>pas de syncope / post-ACR ?"}
    J -->|Oui| K["NTG 0,4 mg SL q 5 min<br/>(Cesser si 4 doses sans amélioration OU chute TAS ≥ 30 mmHg)"]
    J -->|Non| STOP
```

---

## Règles critiques et pièges d'examen

1. **Chute cumulative de TAS ≥ 30 mmHg** : toujours comparer à la **TAS préadministration de la 1re dose**, peu importe si le patient a changé de protocole (ex. passé de Dyspnée cardiaque à Ischémie cardiaque).
2. **Seuils de TAS selon la FC (en ischémie cardiaque)** :
   - FC **50–100 bpm** → TAS doit être **≥ 100 mmHg**.
   - FC **100–130 bpm** → TAS doit être **≥ 110 mmHg**.
   - FC **< 50** ou **> 130 bpm** → **Contre-indication absolue**.
3. **Disparition puis récidive** : si les symptômes disparaissent (traitement cessé) puis réapparaissent, **recommencer à la dose initiale** (repartir le compteur de 4 doses).
4. **Apparition d'une contre-indication** : cesser la NTG pour le tableau clinique concerné **pour le reste de l'intervention**.
5. **CPAP (Valve de Boussignac) en dyspnée cardiaque** *(PowerPoint APP sujet conscient / CPAP)* :
   - Indiquée dès la **détresse respiratoire** en OAP (ou insuffisance respiratoire à A-V).
   - Débit initial **15 L/min** (≈ 5 cmH₂O), ↑ par paliers de **5 L/min q 3–5 min** (max **25 L/min** ≈ 10 cmH₂O) pour viser **SpO₂ ≥ 96 %** et amélioration respiratoire.
   - **CI CPAP** : hypotension (TAS < 100 mmHg), P ou U, bradypnée, pneumothorax, pédiatrie, AVC/TCC avec ↑ PIC.
   - Ne jamais retirer la CPAP pour « vérifier » une amélioration ; si CI apparaît, basculer vers ballon-ventilatoire / Oxylator.
6. **Inhibiteurs PDE5 (< 48 h)** : Sildénafil (Viagra, Revatio), Tadalafil (Cialis, Adcirca), Vardénafil (Levitra, Staxyn) — inclut les suppléments sexuels.

## Effets indésirables
Céphalée (très fréquente), étourdissements, faiblesse, paresthésie, sensation de tête légère, hypotension, bradycardie/tachycardie, palpitations, syncope, nausées/vomissements, sécheresse buccale.
