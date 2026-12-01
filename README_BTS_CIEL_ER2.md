# 🔴 CAN / CNA — BTS CIEL option ER, 2e année

**Lycée Baggio, Lille** · Chaîne d'acquisition vibratoire pour la **maintenance prédictive** des broches CNC
Projet client : **CREATEC Industrie**

> Détecter l'usure d'une broche **avant la panne** : du capteur de vibration jusqu'au voyant d'alarme.

---

## 🎯 Objectifs

- Analyser un **schéma électronique réel** (M5Stack Tab5) et identifier ses convertisseurs : ES7210, ES8388, NS4150B, INA226, LDO audio…
- Exploiter des **datasheets** de capteurs : BMI270, ADXL355, ADXL1002
- Dimensionner une chaîne d'acquisition : $F_e = 2{,}56 \times f_{max}$, plage, bits, $\Delta f$, débit
- Calculer les **indicateurs vibratoires** : RMS, facteur de crête, kurtosis, vitesse efficace
- Classer une machine selon la norme **ISO 20816-3** (zones A, B, C, D)
- Reconnaître les défauts par leurs **raies** : balourd (1×), désalignement (2×, 3×), roulement (BPFO ≈ 3,57 × $f_r$)
- Mettre en œuvre l'**analyse d'enveloppe** et argumenter le choix **edge / serveur** ; boucle **4–20 mA**
- Modéliser la solution en **SysML** (bdd / ibd)

---

## 📁 Contenu du dossier

| Fichier | Rôle |
|---|---|
| `Cours_CAN_CNA_Maintenance_Predictive_CIEL2.pptx` | Diaporama (36 diapos : calculs pas à pas avec unités, RMS / crête / kurtosis, fenêtres, lexique de 28 mots-clés) |
| `TP_CAN_CNA_Maintenance_Predictive_CIEL2_ELEVE.docx` | Sujet du TP — commence par un **exercice corrigé** (ventilateur 1 500 tr/min) ; analyse du schéma Tab5 puis chaîne vibratoire |
| `portail_can_cna.html` | Outil interactif commun — onglet **Cas industriel** : défaut, gravité, vitesse, plage, préréglages IMU / ADXL355 / chaîne industrielle |
| `TP_CAN_CNA.ipynb` | Notebook Python (Google Colab) commun — partie 8 complète pour ER2 |

> 👩‍🏫 `TP_CAN_CNA_Maintenance_Predictive_CIEL2_CORRIGE.docx` est réservé à l'enseignant.

---

## 🚀 Démarrer

### 1. Le portail HTML
1. Ouvrir `portail_can_cna.html` (Chrome, Edge, Firefox — hors ligne).
2. Source **CNC** → panneau **Cas industriel**.
3. Choisir un défaut et sa gravité, puis tester les 3 préréglages de chaîne :
   - IMU interne du Tab5 · 1,6 kHz · 16 bits
   - Accéléromètre type ADXL355 · 4 kHz · 16 bits
   - Chaîne industrielle · 12,8 kHz · 16 bits
4. Comparer le tableau des indicateurs avant / après conversion et le voyant andon.

### 2. Le notebook Python
1. [Google Colab](https://colab.research.google.com) → *Fichier → Importer un notebook* → `TP_CAN_CNA.ipynb`.
2. Partie 0 :
   ```python
   CLASSE = "ER2"
   ```
3. *Exécution → Tout exécuter*. Les cellules **⚙️ outils** des parties 1, 2 et 7.1 s'exécutent automatiquement (elles définissent des fonctions utilisées ensuite) : pas de questions à traiter dans ces parties.
4. Répondre aux questions ✍️ marquées **🔴**.

---

## 🧭 Votre parcours dans le notebook

| Partie | À faire |
|---|:-:|
| 0. Préparation | ✅ |
| 1–2. Signal, échantillonnage | ⚙️ exécuter seulement |
| 3. Repliement de spectre | ✅ |
| 4.1–4.4 Quantification, SNR, plage | ✅ |
| 5. Reconstruction | — |
| 6. Dimensionner un convertisseur | ✅ |
| 7.1 CNA R-2R (Thévenin) | ⚙️ exécuter seulement |
| 7.3 Non-linéarité (DNL / INL) | ✅ |
| **8.1** Exercice corrigé : broche CNC 6 000 tr/min | ✅ |
| **8.2–8.3** Signaux, indicateurs, voyant andon | ✅ |
| **8.4** Spectre et fenêtres (1×, 2×, BPFO) | ✅ |
| **8.5** Analyse d'enveloppe | ✅ |
| **8.6** Choix de la chaîne + recommandation CREATEC | ✅ |
| Bilan | ✅ |

---

## 📐 Formules à retenir

| Grandeur | Formule | Unité |
|---|---|---|
| Fréquence de rotation | $f_r = \text{tr/min} / 60$ | Hz |
| Défaut de bague extérieure | $BPFO \approx 3{,}57 \times f_r$ | Hz |
| Échantillonnage vibratoire | $F_e = 2{,}56 \times f_{max}$ | Hz |
| Quantum | $q = PE / 2^N$ | g ou V |
| Résolution / durée FFT | $\Delta f = F_e / N$ ; $T = N / F_e$ | Hz ; s |
| Valeur efficace | $a_{RMS} = \sqrt{\tfrac{1}{N}\sum a_i^2}$ | g |
| Facteur de crête | $FC = a_{crête} / a_{RMS}$ | — (> 4 : chocs) |
| Kurtosis | $K = \mu_4 / \sigma^4$ | — (≈ 3 bruit, > 4 chocs) |
| Vitesse vibratoire | $v = a / (2\pi f)$ | m/s (a en m/s², 1 g = 9,81 m/s²) |
| Boucle 4–20 mA (12 bits) | $I = 4 + 16 \times code / 4095$ | mA |

**ISO 20816-3, machine rigide, groupe 2** (vitesse RMS 10–1 000 Hz)

| Zone | Seuil | Décision |
|---|---|---|
| A | ≤ 1,4 mm/s | machine neuve |
| B | ≤ 2,8 mm/s | fonctionnement acceptable |
| C | ≤ 4,5 mm/s | surveiller, planifier l'intervention |
| D | > 4,5 mm/s | danger : arrêt |

> ⚠️ Un défaut de roulement débutant reste souvent en zone A/B : c'est le **kurtosis** et l'**enveloppe** qui le révèlent, à condition que $F_e$ soit assez élevée pour « voir » la résonance des chocs (~3 kHz).

---

## 🔗 Ressources

- **M5Stack Tab5** : [documentation](https://docs.m5stack.com/en/core/Tab5) · [schéma électrique (PDF)](https://m5stack-doc.oss-cn-shenzhen.aliyuncs.com/1132/Tab5_Schematics_PDF.pdf)
- **ES7210** (CAN ΔΣ 4 voies, U13) : [datasheet (PDF)](https://files.waveshare.com/wiki/common/ES7210_DS.pdf)
- **ES8388** (codec, U14) : [datasheet (PDF)](https://www.armdesigner.com/download/ES8388_datasheet.pdf)
- **INA226** (mesure de courant, U31) : [datasheet TI](https://www.ti.com/lit/gpn/ina226)
- **BMI270** (IMU du Tab5) : [Bosch Sensortec](https://www.bosch-sensortec.com/products/motion-sensors/imus/bmi270/)
- **ADXL355** (accéléromètre 20 bits bas bruit) : [Analog Devices](https://www.analog.com/en/products/adxl355.html)
- **ADXL1002** (±50 g, bande DC–11 kHz) : [Analog Devices](https://www.analog.com/en/products/adxl1002.html)
- CAN de l'ESP32-P4 : [documentation Espressif](https://docs.espressif.com/projects/esp-idf/en/stable/esp32p4/api-reference/peripherals/adc/index.html)
- **SysML** : [spécification OMG](https://www.omg.org/spec/SysML/)
