# 09 — Analgésie, Fièvre & Antiémétique : Acétaminophène, Ibuprofène, Fentanyl & Ondansétron

> **Protocoles associés** : **Douleur aiguë** (p. 63–65), **Fièvre** (p. 87), **Nausées et vomissements** (p. 69)  
> **Règle de consentement** : Ces 4 molécules ne traitent pas des conditions vitales → **consentement explicite du patient OBLIGATOIRE**.

---

## 1. Tableau comparatif des analgésiques & antipyrétiques (approche multimodale)

| Critère | Acétaminophène (TylenolMD) | Ibuprofène (AdvilMD) | Fentanyl *(contrôle réglementaire)* |
| :--- | :--- | :--- | :--- |
| **Classe** | Analgésique et antipyrétique | AINS (analgésique et antipyrétique) | Opioïde synthétique |
| **Inclusions : Douleur aiguë** | • Douleur **légère à sévère (≥ 1/10)**<br>• **ET âge ≥ 3 mois** | • Douleur **modérée à sévère (≥ 4/10)**<br>• **ET âge ≥ 6 mois et < 65 ans** | • Patient **alerte (« A »)**<br>• **ET douleur sévère (≥ 7/10)**<br>• **ET âge ≥ 4 ans** |
| **Inclusions : État fébrile** | • Tableau d'**état fébrile** (T° ≥ 38 °C infectieuse)<br>• **ET âge ≥ 3 mois** | • Tableau d'**état fébrile**<br>• **ET âge ≥ 6 mois et < 65 ans**<br>• **ET** prise récente acétaminophène **< 6 h** *(ou acétaminophène CI)* | *(Non indiqué pour la fièvre)* |
| **Exclusions / Contre-indications** | • Allergie à l'acétaminophène<br>• **ATCD maladie hépatique** ou **greffe du foie**<br>• **Prise récente (< 6 h)** d'acétaminophène OU atteinte dose max (**4000 mg/24 h** ou **75 mg/kg/24 h**)<br>• *(Ischémie cardiaque : ne pas administrer)* | • Allergie ibuprofène / AAS / AINS<br>• **TAS > 180 mmHg**<br>• ATCD **maladie hépatique**, **insuffisance cardiaque** ou **insuffisance rénale**<br>• ATCD **perforation / ulcère / saignement digestif**<br>• **Grossesse**<br>• **Traumatisme crânien cérébral (TCC)**<br>• Coagulopathie ou prise d'**anticoagulants / antiplaquettaires** *(exclut AAS 80 mg die)*<br>• Prise récente ibuprofène **(< 6 h)** ou autre AINS **(< 12 h)** ou dose max (**1200 mg/24 h** ou **40 mg/kg/24 h**)<br>• **AVC aigu** ou **Ischémie cardiaque**<br>• **Varicelle active** | **Absolues :**<br>• **Âge 0–3 ans**<br>• Allergie au fentanyl<br>• **TAS < 100 mmHg** *(péd. < 70 + 2×âge)*<br>• **FR < 12/min** *(péd. < 15/min)*<br>• État d'éveil **« V-P-U »**<br>• **Céphalée comme plainte principale**<br>**Relatives (autorisation USC obligatoire) :**<br>• **Âge 4–13 ans** *(projet pilote)*<br>• Prise d'**opioïdes ≤ 4 h**<br>• **Femme enceinte en travail** |
| **Voie & Présentation** | **PO** : Comprimés **325 mg** (prioriser) ou gouttes **80 mg/ml** | **PO** : Comprimés **200 mg** ou gouttes **40 mg/ml** | **IN ou IM** *(IM si congestion, épistaxis, vasoconstriction)* : Ampoule **50 µg/ml** |
| **Posologie** | `< 25 kg` : **15 mg/kg** (gouttes)<br>`25–49 kg` : **325 mg** (1 co) ou 4 ml<br>`50–74 kg` : **650 mg** (2 co) ou 8 ml<br>`≥ 75 kg` : **975 mg** (3 co) ou 12 ml | `< 40 kg` : **10 mg/kg** (gouttes)<br>`≥ 40 kg` : **400 mg** (2 co) ou 10 ml | **Calculateur MSSS obligatoire** (`msss.gouv.qc.ca/professionnels/calculateur-fentanyl/`) :<br>• **4–69 ans** : **1,5 µg/kg** (subs. 0,75 ; max **100 µg**)<br>• **70–79 ans** : **1,0 µg/kg** (subs. 0,50 ; max **100 µg**)<br>• **80–89 ans** : **1,0 µg/kg** (subs. 0,50 ; max **75 µg**)<br>• **≥ 90 ans** : **1,0 µg/kg** (subs. 0,50 ; max **50 µg**) |
| **Répétition** | **Dose unique** (aucune) | **Dose unique** (aucune) | **q 15 min** (demi-dose), **aucun max** |
| **Cinétique** | Début **< 60 min** \| Durée **4–6 h** | Début **30–60 min** \| Durée **4–6 h** | Début **5–10 min** (IN > IM) \| Durée **30–60 min** (IM > IN) |

---

## Arbre décisionnel — Douleur aiguë & Fièvre

```mermaid
flowchart TD
    A["Douleur aiguë (ou chronique exacerbée) / Fièvre ≥ 38 °C"] --> B["Interventions prioritaires + méthodes non pharmaco<br/>+ Consentement explicite obligatoire"]
    B --> C{"Douleur ou Fièvre ?"}

    C -->|"Fièvre infectieuse"| F1{"Âge ≥ 3 mois et pas de CI ?"}
    F1 -->|Oui| TYL["Acétaminophène PO (documenter T° avant !)"]
    F1 -->|"Prise < 4-6h ou CI (et ≥ 6 mois à < 65 ans)"| ADV["Attendre ~30 min post-Tylenol si récent, puis Ibuprofène PO"]

    C -->|"Douleur aiguë"| D{"Intensité (0-10) ?"}
    D -->|"Légère (1-3/10)"| TYL2["Acétaminophène PO (≥ 3 mois)"]
    D -->|"Modérée (4-6/10)"| CO1["Coanalgésie : Acétaminophène PO + Ibuprofène PO (si 6 mois–64 ans, sans CI)"]
    D -->|"Sévère (≥ 7/10)"| CO2["Coanalgésie : Acétaminophène + Ibuprofène<br/>+ Fentanyl IN/IM (si « A », ≥ 4 ans, sans CI)"]
    CO2 --> FEN{"CI relative Fentanyl ?<br/>(4-13 ans, opioïdes ≤ 4h, enceinte en travail)"}
    FEN -->|Oui| USC["Appel USC obligatoire AVANT préparation"]
    FEN -->|Non| CALC["Calculateur MSSS + Double vérification 2 TAP"]
```

### Contrôle réglementaire du Fentanyl (à ne jamais oublier !)
1. **Surveillance permanente** par le paramédic (excluant le stagiaire) lorsqu'il n'est pas sous clé.
2. **Calculateur officiel du MSSS obligatoire** pour chaque préparation autonome.
3. **Double vérification entre les 2 TAP** pour chaque dose (1re et subséquentes) : absence de CI, âge/poids, dose/volume, délai, intégrité du produit. En transport, considérer l'arrêt du véhicule (ou double validation avec l'USC).
4. **Post-Fentanyl** : surveiller **FR** et **échelle de Richmond**. Si bradypnée avec hypoventilation OU Richmond **-3 à -5** → **Naloxone 0,4 mg IM** (Fiche 05).

---

## 2. Ondansétron (ZofranMD) — Nausées et vomissements

| Critère | Détails PICPSP 2026 |
| :--- | :--- |
| **Classe** | Antiémétique *(Début **15–30 min** \| Demi-vie 3–4 h \| Durée **6–8 h**)* |
| **Inclusions** | • Patient **≥ 6 mois**<br>• **ET poids ≥ 8 kg**<br>• **ET présence de vomissements répétés (≥ 2)** |
| **Exclusions / Contre-indications** | • Allergie à l'ondansétron<br>• **Histoire d'arythmie maligne** (syncope inexpliquée, QT long, torsade de pointe, malformation cardiaque, etc.)<br>• **Intoxication médicamenteuse**<br>• **Grossesse ou allaitement** |
| **Présentation & Voie** | Comprimés à dissolution rapide de **4 mg** (**PO** — laisser fondre sur la langue, sans eau) |
| **Posologie** | • **8–14 kg** : **2 mg** (½ comprimé — couper avec des gants)<br>• **15–29 kg** : **4 mg** (1 comprimé)<br>• **≥ 30 kg** : **8 mg** (2 comprimés) |
| **Répétition** | **Dose unique** (aucune répétition) |
| **Particularités** | • **Éviter de toucher le comprimé avec les mains** (port de gants).<br>• Ne prévient pas le mal des transports.<br>• Effets indésirables : céphalée, étourdissements, somnolence, fatigue, constipation/diarrhée. |
