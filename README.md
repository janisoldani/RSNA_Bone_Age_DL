# RSNA Bone Age – Knochenalter aus Handröntgenbildern

FHNW, Modul Deep Learning (HS26) · Janis Oldani, Miro Blenke

Aus einem Röntgenbild der Hand schätzen wir das **Knochenalter in Monaten** (Regression). Wir vergleichen ein auf ImageNet vortrainiertes **ResNet18** mit einem **eigenen CNN**.

**Das ganze Projekt steht in einem Notebook:** [`notebooks/rsna_bone_age.ipynb`](notebooks/rsna_bone_age.ipynb). Alle Ausgaben sind gespeichert, es muss nichts ausgeführt werden. Falls GitHub das Notebook nicht anzeigt: [nbviewer](https://nbviewer.org/github/janisoldani/RSNA_Bone_Age_DL/blob/main/notebooks/rsna_bone_age.ipynb) oder [Colab](https://colab.research.google.com/github/janisoldani/RSNA_Bone_Age_DL/blob/main/notebooks/rsna_bone_age.ipynb).

## Ergebnis

Daten: [RSNA Bone Age](https://www.kaggle.com/datasets/kmader/rsna-bone-age), 12'611 Bilder, fester Split 70/15/15, stratifiziert nach Altersgruppe und Geschlecht. MAE in Monaten, das Test-Set (1'892 Bilder) wurde einmal am Schluss ausgewertet.

| Modell | Val-MAE | Test-MAE | Test-R² |
| --- | --- | --- | --- |
| Baseline: Median pro Geschlecht | 31.3 | 31.35 | −0.03 |
| ResNet18 (ImageNet), Startkonfiguration | 9.51 | 9.13 | 0.915 |
| Eigenes CNN (2.4 Mio. Parameter) | 10.03 | 9.71 | 0.908 |
| **ResNet18 mit Geschlecht als Zusatz-Input** | **8.52** | **8.55** | **0.928** |

## Bewertungsraster → Abschnitt im Notebook

| Rasterpunkt | Abschnitt |
| --- | --- |
| 1 Datensatzanalyse | 1–10 |
| 2 Datenaufbereitung und Splitting | 11, 15 |
| 3 Metriken | 12 |
| 4 Data Augmentation | 16 |
| 5 Lossfunktion | 13 |
| 6 Modellwahl / Baseline-Netzwerk (ResNet18) | 14, 18 |
| 7 Eigenes Modell-Design | 19, 20k |
| 8 Performanceanalyse und Vergleich | 21 |
| 9 Parameterstudien und Experimente | 20, Experimentierjournal |
| 10 Fehleranalyse | 22 |
| 11 Bonus: Grad-CAM | 23 |

Zusammenfassung, Data Leakage und Einschränkungen stehen im Fazit am Schluss des Notebooks.

## Ausführen (optional)

Training und Auswertung liefen lokal auf einer NVIDIA GeForce RTX 2060 SUPER (Python 3.11, PyTorch 2.15), alle Läufe zusammen rund 5.5 Stunden.

```bash
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install torch==2.15.0 torchvision==0.29.2 --index-url https://download.pytorch.org/whl/cu132   # ohne NVIDIA-GPU: .../whl/cpu
pip install -r requirements.txt
```

- **Abschnitte 1–15** laden den Datensatz mit `kagglehub` (ca. 9 GB) und erzeugen die verkleinerten Bilder in `data/bilder_256/`.
- **Ab Abschnitt 16** braucht der Trainingsteil nur [`data/split.csv`](data/split.csv) und die verkleinerten Bilder. Bilder und Checkpoints sind zu gross fürs Repository.
