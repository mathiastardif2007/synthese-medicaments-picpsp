# 07 — Glycémie : Solution glucosée, Glucagon & BaqsimiMD

> **Protocole** : **Hypoglycémie** (PICPSP p. 88–89) + **Fiche Glucagon** (p. 189)  
> **Sources cours** : *Examens neurologiques (corrigé)* — Diapos glycémie  
> **Seuil d'intervention** : **Glycémie capillaire < 4,0 mmol/L**

---

## 1. Valeurs cibles & Seuils cliniques *(PowerPoint Examens neurologiques)*

| Situation | Valeur (mmol/L) | Interprétation / Particularité |
| :--- | :---: | :--- |
| **Normale à jeun / avant repas** | **4,0 – 7,0 mmol/L** | Cible physiologique |
| **Normale 2 h post-repas** | **5,0 – 10,0 mmol/L** | Cible physiologique |
| **Hypoglycémie (seuil PICPSP)** | **< 4,0 mmol/L** | **Indication de traitement** |
| **Hypoglycémie sévère (altération conscience)** | **< 2,8 mmol/L** | Dégradation marquée jusqu'au coma *(peut survenir > 2,8 chez le patient gériatrique)* |
| **Hyperglycémie** | **> 10,0 mmol/L** | Surveillance |
| **Acidocétose diabétique (ACD)** | **> 19,0 mmol/L** | Polyurie, polydipsie, débalancements électrolytiques |
| **Coma hyperglycémique** | **> 33,0 mmol/L** | Mortalité élevée (10–50 %) |

> **Piège des β-bloquants** : Les bêta-bloquants masquent les signes adrénergiques d'hypoglycémie (tachycardie, tremblements, diaphorèse) → le patient peut passer directement à l'altération de conscience / coma sans signes précurseurs.

### Quand prendre une glycémie dans les PICPSP ? (Astuce du « D »)
Altération de l'état de conscience • Problème de comportement/santé mentale • **AVC aigu** • **Convulsions** • **Intoxication** • **Syncope** • RCSP • Problèmes liés à la chaleur (absorption accélérée de l'insuline) • Problèmes liés au froid/hypothermie (si altération ou frissonnements persistants).

---

## 2. Comparatif des traitements de l'hypoglycémie (< 4,0 mmol/L)

| Paramètre | Solution glucosée PO | BaqsimiMD (Glucagon IN) | Glucagon IM (GlucaGenMD) |
| :--- | :--- | :--- | :--- |
| **Inclusions** | • **Glycémie < 4,0 mmol/L**<br>• **ET patient CAPABLE** de prendre PO | • **Glycémie < 4,0 mmol/L**<br>• **ET âgé ≥ 4 ans** *(à favoriser)*<br>• **ET incapable PO** OU **< 4,0 mmol/L 15 min après la 2e dose PO** | • **Glycémie < 4,0 mmol/L**<br>• **ET incapable PO** OU **< 4,0 mmol/L 15 min après la 2e dose PO**<br>*(privilégié si < 4 ans)* |
| **Exclusions / CI** | • **Incapacité PO** : agitation, confusion, altération de conscience, convulsions, problème de déglutition (aphasie, dysarthrie, asymétrie faciale), vomissements | • **Âge < 4 ans** (utiliser IM)<br>• *(Si problème d'approvisionnement en glucagon IM, Baqsimi = 1 seule dose de 3 mg IN pour ≥ 4 ans)* | • **Anaphylaxie au latex** *(à considérer seulement pour GlucaGenMD)* |
| **Présentation** | **≥ 15 g de glucides** :<br>• Tube *Insta-GlucoseMD* (24 g)<br>• Tube *Dex4MD* (15 g)<br>• 125 ml de jus de fruits | Injecteur nasal unidose de **3 mg** (poudre) | Poudre lyophilisée **1 mg/ml** après reconstitution (fiole 1 ml + seringue diluant) |
| **Posologie** | **15–24 g PO** | **3 mg IN** (1 injecteur, 1 narine — enfoncer piston jusqu'au **2e niveau de pression**) | **< 25 kg** : **0,5 mg (0,5 ml) IM**<br>**≥ 25 kg** : **1 mg (1 ml) IM** |
| **Répétition** | **q 15 min** (2 fois avant de passer au glucagon).<br>Puis q 15 min PRN pour maintenir ≥ 4,0. | **1 répétition après 15 min** si indications encore présentes *(sauf si utilisé en remplacement de pénurie IM : 1 seule dose)* | **1 répétition après 15 min** si indications encore présentes |
| **Cinétique** | Absorption digestive rapide | Début **5–15 min** \| Durée **60–90 min** | Début **5–15 min** \| Demi-vie **30–45 min** \| Durée **60–90 min** |

---

## Arbre décisionnel — Protocole Hypoglycémie

```mermaid
flowchart TD
    A["Tableau clinique d'hypoglycémie → Glycémie capillaire"] --> B{"Glycémie < 4,0 mmol/L ?"}
    B -->|Non| NORM["Rechercher autre cause ; si post-tx, contrôler q 15 min"]
    B -->|Oui| C{"Patient CAPABLE de prendre PO ?<br/>(Pas d'agitation, confusion, altération, convulsion,<br/>dysphagie/aphasie/dysarthrie, vomissements)"}

    C -->|Oui| D["Solution glucosée PO (≥ 15 g glucides)"]
    D --> E["Contrôle glycémie à 15 min"]
    E -->|"≥ 4,0"| OK["Contrôle q 15 min + Sol. glucosée PO PRN"]
    E -->|"< 4,0"| F["2e dose Solution glucosée PO (≥ 15 g)"]
    F --> G["Contrôle glycémie à 15 min"]
    G -->|"≥ 4,0"| OK
    G -->|"< 4,0"| GLUC

    C -->|Non| PUMP["Si pompe à insuline : mettre sur PAUSE/ARRÊT<br/>(ou déconnecter tubulure / retirer cathéter SC)"]
    PUMP --> GLUC{"Âge ≥ 4 ans ?"}
    GLUC -->|Oui| BAQ["Baqsimi 3 mg IN (prioritaire)<br/>(ou Glucagon IM si indisponible)"]
    GLUC -->|Non| G_IM["Glucagon IM (< 25 kg : 0,5 mg ; ≥ 25 kg : 1 mg)"]

    BAQ & G_IM --> RE["Réévaluer à 15 min :<br/>• Dès que capable PO → Sol. glucosée PO<br/>• Si encore < 4,0 et incapable PO → 2e dose Glucagon/Baqsimi (max 1 rép.)"]
```

---

## Particularités & Pièges d'examen
1. **Pompe à insuline** : Toujours la mettre sur **pause/arrêt** (ou déconnecter) chez le patient incapable de prendre PO en hypoglycémie.
2. **Doses préalables** : Si le patient a reçu du glucagon IM ou Baqsimi IN avant l'arrivée des paramédics → prendre la glycémie et réadministrer **15 min après la 1re dose** si les indications persistent.
3. **Vomissements** : Considérer Glucagon puis **Ondansétron** (protocole *Nausées et vomissements*).
4. **Alimentation post-glucagon** : Le glucagon vide les réserves hépatiques de glycogène (néoglucogenèse) ; il faut donc **administrer des glucides PO dès que l'état du patient le permet** pour éviter la récidive d'hypoglycémie.
5. **Apporter le glucomètre ou carnet de glycémie** au centre receveur si possible.

## Effets indésirables
- **Glucagon / Baqsimi** : Nausées, vomissements (fréquents — placer en décubitus latéral si inconscient).
