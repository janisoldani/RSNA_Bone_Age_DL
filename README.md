# RSNA Bone Age – Knochenalter aus Handröntgenbildern

FHNW, Modul Deep Learning (HS26) · Janis Oldani, Miro Blenke

Aus einem Röntgenbild der linken Hand schätzen wir das **Knochenalter in Monaten** (Regression). Wir vergleichen ein auf ImageNet vortrainiertes **ResNet18** mit einem **eigenen CNN**, untersuchen in einer Parameterstudie, welche Entscheide wie viel bringen, und analysieren die Fehler des besten Modells.

**Daten:** [RSNA Bone Age](https://www.kaggle.com/datasets/kmader/rsna-bone-age) auf Kaggle, 12'611 Röntgenbilder mit Knochenalter (1–228 Monate) und Geschlecht. Fester Split 70/15/15 (Train/Val/Test), stratifiziert nach Altersgruppe und Geschlecht.

## Ergebnis

MAE in Monaten (kleiner ist besser). Das Test-Set (1'892 Bilder) wurde erst ganz am Schluss und nur einmal verwendet.

| Modell | Val-MAE | Test-MAE | Test-R² |
| --- | --- | --- | --- |
| Baseline: Median pro Geschlecht | 31.3 | 31.35 | −0.03 |
| ResNet18 (ImageNet), Startkonfiguration | 9.51 | 9.13 | 0.915 |
| Eigenes CNN (2.4 Mio. Parameter) | 10.03 | 9.71 | 0.908 |
| **ResNet18 mit Geschlecht als Zusatz-Input** | **8.52** | **8.55** | **0.928** |

- Am meisten bringt das ImageNet-Vortraining (2.5 Monate), dann 224 statt 128 Pixel (1.1) und das Geschlecht als Zusatz-Input (1.0). Die Lernrate 1e-4 ist richtig gewählt (1e-3 bzw. 1e-5 sind 0.6 bzw. 1.5 Monate schlechter), die Batchgrösse (16–64) spielt kaum eine Rolle.
- Beim eigenen CNN ist BatchNorm unverzichtbar: Ohne lernt es gar nichts.
- 74 % der Testbilder liegen höchstens ein Jahr daneben.
- Mädchen und Jungen werden gleich genau geschätzt. Ältere Jungen werden aber im Mittel um rund 5 Monate unterschätzt.
- Die grössten Fehler betreffen meist ungewöhnliche Aufnahmen (wenig Kontrast, falsche Ansicht, auf dem Kopf).

## Wo finde ich was?

Das ganze Projekt steht in **einem Notebook**: [`notebooks/rsna_bone_age.ipynb`](notebooks/rsna_bone_age.ipynb) ([in Colab öffnen](https://colab.research.google.com/github/janisoldani/RSNA_Bone_Age_DL/blob/main/notebooks/rsna_bone_age.ipynb)). Alle Ausgaben sind gespeichert. Die Abschnitte folgen dem Bewertungsraster:

| Rasterpunkt | Abschnitt im Notebook |
| --- | --- |
| 1 Datensatzanalyse | 1–10 |
| 2 Datenaufbereitung und Split | 11, 15 |
| 3 Metriken | 12 |
| 5 Lossfunktion | 13 |
| 6 Baseline und vortrainiertes Modell (ResNet18) | 14, 18 |
| 4 Augmentation | 16 |
| – Trainingsloop | 17 |
| 7 Eigenes CNN | 19 |
| 9 Parameterstudien und Experimentierjournal | 20, Journal |
| 8 Vergleich auf dem Test-Set | 21 |
| 10 Fehleranalyse und Fairness | 22 |
| 11 Bonus: Grad-CAM | 23 |
| – Fazit (inkl. Data Leakage und Einschränkungen) | am Schluss |

Weitere Dateien:

| Datei | Inhalt |
| --- | --- |
| [`data/split.csv`](data/split.csv) | Fester Train/Val/Test-Split |
| [`docs/Projektplan_RSNA_Bone_Age.md`](docs/Projektplan_RSNA_Bone_Age.md) | Ziel, Bewertungsraster, Zeitplan, Schritte |
| [`docs/Projektlog.md`](docs/Projektlog.md) | Aktueller Stand, Checkpoints, Verlauf der Arbeit |
| [`requirements.txt`](requirements.txt) | Python-Pakete |

Nicht im Repository, weil zu gross: die verkleinerten Bilder (`data/bilder_256/`, ca. 220 MB) und die Checkpoints der Modelle (`checkpoints/`).

## Hardware

| Teil | Wo | Hardware |
| --- | --- | --- |
| Datenanalyse, Split, Verkleinern der Bilder (1–15) | Laptop, lokal | nur CPU |
| Training und Auswertung (16–23) | eigener PC mit NVIDIA-GPU, lokal | CPU Intel Core i7-9700F, 32 GB RAM, **GPU NVIDIA GeForce RTX 2060 SUPER (8 GB)** |
| Erste 7 Epochen von ResNet18 Start | Google Colab | nur CPU (keine GPU verfügbar) |

Software: Python 3.11, PyTorch 2.15 mit CUDA, Mixed Precision auf der GPU. Eine ResNet18-Epoche dauert auf der RTX 2060 SUPER rund 47 Sekunden, auf der Colab-CPU rund 47 Minuten. Alle 18 Trainingsläufe zusammen brauchten rund 5.5 Stunden GPU-Zeit.

## Ausführen

```bash
python -m venv .venv
.venv\Scripts\activate          # macOS/Linux: source .venv/bin/activate
pip install torch==2.15.0 torchvision==0.29.2 --index-url https://download.pytorch.org/whl/cu132   # ohne NVIDIA-GPU: .../whl/cpu
pip install -r requirements.txt
```

- **Abschnitte 1–15** laufen lokal. Beim ersten Ausführen lädt `kagglehub` den Datensatz herunter (ca. 9 GB). Abschnitt 15 erzeugt die verkleinerten Bilder `data/bilder_256/` und `data/bilder_256.zip`.
- **Ab Abschnitt 16** ist der Trainingsteil eigenständig und braucht nur `split.csv` und die verkleinerten Bilder:
    - **Lokal mit NVIDIA-GPU:** PyTorch wie oben **vor** `requirements.txt` installieren (sonst kommt die CPU-Version), Bilder nach `data/bilder_256/` entpacken und das Notebook ab Abschnitt 16 ausführen. In der Ausgabe von 16a muss `Gerät: cuda` stehen.
    - **In Colab:** In Google Drive unter «Meine Ablage» den Ordner `RSNA_Bone_Age` mit `bilder_256.zip` und `split.csv` anlegen, das Notebook in Colab öffnen, Laufzeittyp GPU wählen und ab Abschnitt 16 ausführen. Checkpoints landen in `RSNA_Bone_Age/checkpoints/`.
- **Fertige Läufe werden nicht neu trainiert:** Liegt ein Checkpoint schon vor, setzt das Training dort fort.
