# RSNA Bone Age – Knochenalter aus Handröntgenbildern

FHNW, Modul Deep Learning (HS26) · Janis Oldani, Miro Blenke

Wir schätzen aus einem Röntgenbild der linken Hand das **Knochenalter in Monaten** (Regression) und vergleichen ein vortrainiertes Netz (ResNet18) mit einem eigenen CNN.

**Daten:** [RSNA Bone Age](https://www.kaggle.com/datasets/kmader/rsna-bone-age) auf Kaggle, 12'611 Röntgenbilder mit Knochenalter (1–228 Monate) und Geschlecht.

## Struktur

```
├── notebooks/
│   └── rsna_bone_age.ipynb       Das ganze Projekt in einem Notebook (Abgabe)
├── data/
│   └── split.csv                 Fester Train/Val/Test-Split (70/15/15)
├── docs/
│   ├── Projektplan_RSNA_Bone_Age.md   Zeitplan, Schritte, Bewertungsraster
│   ├── Projektlog.md                  Aktueller Stand und Verlauf
│   └── Training_lokal_mit_GPU.md      Anleitung für das Training auf einer eigenen NVIDIA-GPU
└── requirements.txt              Pakete für die lokale Ausführung
```

Nicht im Repository, weil zu gross: die verkleinerten Bilder (`data/bilder_256/`, `data/bilder_256.zip`) und die Checkpoints der Modelle (`checkpoints/`). Sie entstehen beim Ausführen des Notebooks.

## Aufbau des Notebooks

| Abschnitte | Inhalt | Läuft in |
| --- | --- | --- |
| 1–10 | Explorative Datenanalyse | lokal |
| 11 | Train/Val/Test-Split | lokal |
| 12–14 | Metriken, Lossfunktion und Baseline | lokal |
| 15 | Bilder auf 256 × 256 Pixel verkleinern | lokal |
| 16 | Dataset, DataLoader und Augmentation | Colab (GPU) |
| 17 | Trainingsloop | Colab (GPU) |
| 18 | Vortrainiertes Modell: ResNet18 | Colab (GPU) |
| 19 | Eigenes CNN | Colab (GPU) |
| 20 | Parameterstudien | Colab (GPU) |
| – | Experimentierjournal | – |
| 21 | Performancevergleich auf dem Test-Set | Colab (GPU) |
| 22 | Fehleranalyse und Fairness | Colab (GPU) |
| 23 | Bonus: Grad-CAM | Colab (GPU) |
| – | Fazit | – |

Die Abschnitte folgen der Reihenfolge des Bewertungsrasters.

## Ausführen

### Teil 1: lokal (Abschnitte 1–15)

```bash
python -m venv .venv
.venv\Scripts\activate          # Windows; macOS/Linux: source .venv/bin/activate
pip install torch torchvision --index-url https://download.pytorch.org/whl/cpu
pip install -r requirements.txt
```

Beim ersten Ausführen lädt `kagglehub` den Datensatz herunter (ca. 9 GB). Abschnitt 15 erzeugt daraus `data/bilder_256.zip` (ca. 220 MB).

### Teil 2: Colab (ab Abschnitt 16)

1. In Google Drive unter «Meine Ablage» (englisch «My Drive») den Ordner `RSNA_Bone_Age` anlegen und `data/bilder_256.zip` (nicht entpacken) und `data/split.csv` hochladen. In Colab heisst der Pfad dann `/content/drive/MyDrive/RSNA_Bone_Age/`.
2. Notebook in Colab öffnen: [rsna_bone_age.ipynb in Colab](https://colab.research.google.com/github/janisoldani/RSNA_Bone_Age_DL/blob/main/notebooks/rsna_bone_age.ipynb)
3. Laufzeittyp **GPU** wählen und das Notebook **ab Abschnitt 16** ausführen. Die Abschnitte 1–15 brauchen die Originalbilder und werden in Colab nicht ausgeführt.

Der Trainingsteil ist eigenständig: Er bindet Google Drive ein, entpackt die Bilder nach `/content` und speichert die Checkpoints in `MyDrive/RSNA_Bone_Age/checkpoints/`. Lokal läuft er ebenfalls: mit NVIDIA-GPU etwa gleich schnell wie in Colab (Anleitung: [docs/Training_lokal_mit_GPU.md](docs/Training_lokal_mit_GPU.md)), ohne GPU auf der CPU und entsprechend langsam.

## Ergebnisse

MAE in Monaten (tiefer ist besser). Das Test-Set (1892 Bilder) wurde nur einmal ganz am Schluss verwendet (Abschnitt 21).

| Modell | Val-MAE | Test-MAE | Test-R² |
| --- | --- | --- | --- |
| Baseline: Median pro Geschlecht | 31.3 | 31.35 | −0.03 |
| ResNet18 (ImageNet), Startkonfiguration | 9.51 | 9.13 | 0.915 |
| Eigenes CNN (2.4 Mio. Parameter, 60 Epochen) | 10.03 | 9.71 | 0.908 |
| **ResNet18 mit Geschlecht als Zusatz-Input** | **8.52** | **8.55** | **0.928** |

Wichtigste Erkenntnisse aus Parameterstudie und Fehleranalyse: Das ImageNet-Vortraining bringt am meisten (2.5 Monate), dann die Bildgrösse 224 statt 128 Pixel (1.1) und das Geschlecht als Zusatz-Input (1.0). Mädchen und Jungen werden gleich genau geschätzt, ältere Jungen aber im Mittel um rund 5 Monate unterschätzt. Details und Einschränkungen stehen im Fazit des Notebooks.
