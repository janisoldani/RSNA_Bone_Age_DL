# Projektplan RSNA Bone Age

Janis Oldani, Miro Blenke · erstellt 18.11.2026

Ziel: Knochenalter in Monaten aus Handröntgenbildern schätzen (RSNA Bone Age, 12'611 Bilder) und ein vortrainiertes Netz mit einem eigenen CNN vergleichen. Abgabe: **18.12.2026, 12 Uhr** auf Moodle oder als öffentlicher GitHub-Link. Internes Ziel: 17.12. abends.

Der aktuelle Stand und der Verlauf stehen im [Projektlog](Projektlog.md), die Ergebnisse in der [README](../README.md) und im Notebook.

## Bewertungsraster

| Nr. | Rasterpunkt | Schritt | Abschnitt im Notebook |
| --- | --- | --- | --- |
| 1 | Datensatzanalyse | 1 | 1–10 |
| 2 | Datenaufbereitung & Splitting | 2, 4 | 11, 15 |
| 3 | Wahl & Begründung der Metriken | 3 | 12 |
| 4 | Data-Augmentation-Strategie | 5 | 16 |
| 5 | Wahl der Lossfunktion | 3 | 13 |
| 6 | Modellwahl / Baseline-Netzwerk | 7 | 14, 18 |
| 7 | Eigenes Modell-Design | 8 | 19 |
| 8 | Performanceanalyse & Vergleich | 10 | 21 |
| 9 | Parameterstudien & Experimente | 9 | 20, Experimentierjournal |
| 10 | Fehleranalyse | 11 | 22 |
| 11 | Bonus: Explainability (Grad-CAM) | 12 | 23 |

## Zeitplan

| Phase | Zeitraum | Aufwand |
| --- | --- | --- |
| 1 · Daten | 18.11. – 24.11. | 8 h |
| 2 · Pipeline und ResNet18 | 25.11. – 1.12. | 10 h |
| 3 · Eigenes CNN und Experimente | 2.12. – 8.12. | 12 h |
| 4 · Auswertung | 9.12. – 14.12. | 7 h |
| 5 · Abschluss und Puffer | 15.12. – 17.12. | 8 h |
| **Abgabe** | **18.12., 12 Uhr** | – |

## Schritte

Geschätzte gemeinsame Arbeitszeit ohne GPU-Wartezeit. Erledigte Schritte werden abgehakt.

**Phase 1 – Daten**

- [x] **1. Datenanalyse** (3 h): Verteilung, Geschlecht, Altersgruppen, Beispielbilder, Bildeigenschaften, Ausreisser, Duplikate.
- [x] **2. Train/Val/Test-Split** (1.5 h): 70/15/15, stratifiziert nach Altersgruppe × Geschlecht, fest als `data/split.csv`.
- [x] **3. Metriken, Loss und Baseline** (1.5 h): MAE als Hauptmetrik, L1-Loss, Baselines nur auf Train.
- [x] **4. Bilder verkleinern** (2 h): einmalig auf 256 px (Padding statt Strecken), ZIP für Google Drive.

**Phase 2 – Pipeline und erstes Modell**

- [x] **5. Dataset, DataLoader und Augmentation** (3 h): Augmentation nur für Train, Verzicht auf Spiegeln begründen.
- [x] **6. Trainingsloop** (3 h): Seed, Checkpoints, Fortsetzen nach Abbruch, Early Stopping, Lernkurven.
- [x] **7. Vortrainiertes Modell** (4 h): ResNet18 mit ImageNet-Gewichten, ein Ausgang.

**Phase 3 – Eigenes Modell und Experimente**

- [x] **8. Eigenes CNN** (4 h): 5 Faltungsblöcke, Global Average Pooling, jede Entscheidung begründet.
- [x] **9. Parameterstudien** (8 h): je ein Faktor gegenüber der Startkonfiguration, jeder Lauf im Experimentierjournal.

**Phase 4 – Auswertung**

- [x] **10. Performancevergleich** (2 h): Baseline, ResNet18, eigenes CNN, beste Variante auf dem Test-Set (erst hier zum ersten Mal verwendet).
- [x] **11. Fehleranalyse** (3 h): Vorhersage gegen echtes Alter, MAE pro Altersgruppe und Geschlecht, die 10 schlechtesten Bilder.
- [x] **12. Bonus: Grad-CAM** (2 h): Worauf schaut das Netz?

**Phase 5 – Abschluss**

- [ ] **13. Abgabe vorbereiten** (4 h): Texte und Fazit gegenlesen, Repository öffentlich schalten, Colab-Link testen, auf Moodle abgeben.
- [ ] **14. Puffer** (4 h)

## Arbeitsweise

- Vor jedem Abschnitt im Notebook eine Markdown-Zelle «Was machen wir und warum?», nach jedem Plot «Was sehen wir?».
- Nur eine Person bearbeitet das Notebook gleichzeitig: vorher `git pull`, danach committen und pushen.
- Fester Seed und derselbe `split.csv` für alle Läufe, pro Experiment nur einen Faktor ändern.
