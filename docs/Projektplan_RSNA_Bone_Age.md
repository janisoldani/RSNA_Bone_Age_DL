# Projektplan RSNA Bone Age

Stand: 18.11.2026 · Janis Oldani, Miro Blenke

## Überblick

Wir schätzen das Knochenalter in Monaten aus Handröntgenbildern (RSNA Bone Age, 12'611 Bilder) und vergleichen ein vortrainiertes Netz mit einem eigenen CNN. Abgabe ist am **18.12.2026 um 12 Uhr** auf Moodle oder als öffentlicher GitHub-Link. Unser internes Ziel ist der **17.12. abends**.

- **Aufwand:** rund 45 Stunden gemeinsame Arbeit, plus GPU-Laufzeit in Colab, die nebenher läuft.
- **Arbeitsweise:** Wir machen alle Schritte gemeinsam. Datenanalyse lokal in VS Code, Training in Colab (gratis).
- **Bewertet** wird nach dem Raster aus Woche 2 und 6: 10 Pflichtteile plus Bonus (Grad-CAM). Jeder Schritt im Plan nennt die Rasterpunkte, die er abdeckt.
- **Abgabeform:** Jupyter-Notebooks mit Experimentierjournal. Die Outputs bleiben in den Notebooks stehen.

| Nr. | Rasterpunkt | Wo im Plan |
| --- | --- | --- |
| 1 | Datensatzanalyse | Schritt 1 |
| 2 | Datenaufbereitung & Splitting | Schritte 2, 4 |
| 3 | Wahl & Begründung der Metriken | Schritt 3 |
| 4 | Data-Augmentation-Strategie | Schritt 5 |
| 5 | Wahl der Lossfunktion | Schritt 3 |
| 6 | Modellwahl / Baseline-Netzwerk | Schritt 7 |
| 7 | Eigenes Modell-Design | Schritt 8 |
| 8 | Performanceanalyse & Vergleich | Schritt 10 |
| 9 | Parameterstudien & Experimente | Schritt 9 |
| 10 | Fehleranalyse | Schritt 11 |
| 11 | Bonus: Explainability (Grad-CAM) | Schritt 12 |

## Zeitplan

Jede Phase dauert ungefähr eine Woche und endet vor dem nächsten Unterricht (mittwochs). So können wir Fragen jeweils am Mittwoch klären.

| Phase | Zeitraum | Aufwand |
| --- | --- | --- |
| 1 · Daten | 18.11. – 24.11. | 8 h |
| 2 · Pipeline und ResNet18 | 25.11. – 1.12. | 10 h |
| 3 · Eigenes CNN und Experimente | 2.12. – 8.12. | 12 h |
| 4 · Auswertung | 9.12. – 14.12. | 7 h |
| 5 · Abschluss und Puffer | 15.12. – 17.12. | 8 h |
| Q&A Probeprüfung (Unterricht) | 16.12. | – |
| **Abgabe Moodle** | **18.12., 12 Uhr** | – |

Phase 3 ist die schwerste Woche, weil jedes Experiment GPU-Zeit in Colab braucht. Darum soll das erste Modell bis am 1.12. laufen.

## Schritte im Detail

Die Stunden sind geschätzte gemeinsame Arbeitszeit, ohne GPU-Wartezeit. Hakt jeden Schritt ab, wenn er erledigt ist.

### Phase 1 – Daten (18.–24.11.)

- [x] **1. Datenanalyse abschliessen** (3 h, Raster 1)
    - Eure zwei EDA-Notebooks zu einem zusammenführen.
    - Beispielbilder pro Altersgruppe zeigen, z.B. 2, 6, 10, 14 und 18 Jahre.
    - Bildgrössen, Seitenverhältnisse und Helligkeit an rund 500 Bildern prüfen.
    - Ausreisser suchen: verdrehte, invertierte oder sehr dunkle Bilder, Beschriftungen im Bild.
    - Diskussion: wenig Bilder unter 2 und über 17 Jahren, 54 % Jungen und 46 % Mädchen.
- [x] **2. Train/Val/Test-Split** (1.5 h, Raster 2)
    - 70 / 15 / 15 aus den 12'611 Trainingsbildern. Die 200 Kaggle-Testbilder haben kein Label und fallen weg.
    - Stratifiziert nach Altersgruppe × Geschlecht, damit alle drei Teile gleich verteilt sind.
    - Als `split.csv` ins Repository speichern. Beide verwenden ab dann nur noch diese Datei.
- [x] **3. Metriken, Loss und Baseline** (1.5 h, Raster 3 und 5)
    - Hauptmetrik **MAE in Monaten**: direkt verständlich («liegt im Schnitt 9 Monate daneben»). Zusätzlich RMSE und R².
    - Loss: **L1 (MAE)**, passend zur Metrik und robust gegen Ausreisser. Als Alternative MSE oder Huber nennen.
    - Baseline: Immer den Mittelwert vorhersagen, und den Mittelwert pro Geschlecht. Diese MAE muss jedes Netz klar schlagen.
- [x] **4. Bilder verkleinern** (2 h, Raster 2)
    - Alle Bilder einmal lokal auf z.B. 256 px verkleinern und als ZIP in Google Drive legen.
    - Grund: Die Originale sind mehrere GB gross. Verkleinert lädt Colab sie in Minuten und das Training wird viel schneller.

### Phase 2 – Pipeline und erstes Modell (25.11.–1.12.)

- [x] **5. Dataset, DataLoader und Augmentation** (3 h, Raster 4)
    - PyTorch-`Dataset`, das Bild und Alter (optional Geschlecht) zurückgibt.
    - Augmentation nur fürs Training: kleine Rotation (±15°), leichte Verschiebung und Zoom, Helligkeit und Kontrast.
    - Begründen, was ihr **nicht** macht: kein vertikales Spiegeln. Beim horizontalen Spiegeln würden aus linken Händen rechte. Laut EDA kommen rechte Hände nur vereinzelt vor (z. B. ID 12077), darum abwägen, ob Spiegeln hilft oder schadet.
    - Zur Kontrolle ein paar augmentierte Bilder plotten.
- [x] **6. Trainingsloop** (3 h)
    - Wie in Woche 4 empfohlen: Seed setzen, geräteunabhängiger Code, bestes Modell als Checkpoint in Drive speichern, Early Stopping, Lernkurven plotten.
    - Als Funktion schreiben, die ihr für alle Experimente wiederverwendet.
- [x] **7. Vortrainiertes Modell** (4 h, Raster 6)
    - ResNet18 mit ImageNet-Gewichten, letzte Schicht durch einen Ausgang ersetzen (1 Zahl statt 1000 Klassen).
    - Graustufen auf 3 Kanäle duplizieren, Bildgrösse 224.
    - Zuerst nur 2–3 Epochen als Test, dann länger trainieren.

### Phase 3 – Eigenes Modell und Experimente (2.–8.12.)

- [x] **8. Eigenes CNN** (4 h, Raster 7)
    - Klein anfangen: 4–5 Blöcke aus Faltung, BatchNorm, ReLU und Pooling, danach Global Average Pooling und 1 Ausgang.
    - Jede Designentscheidung kurz begründen (Folien Woche 2 und 4).
- [x] **9. Parameterstudien** (8 h, Raster 9)
    - 3–4 Faktoren wählen und jeweils nur einen verändern. Vorschläge:
        - Augmentation an / aus
        - Bildgrösse 128 vs. 224
        - Geschlecht als Zusatz-Input ja / nein
        - Lernrate (z.B. 1e-3 vs. 1e-4) oder eingefroren vs. ganz nachtrainiert
    - Jeden Lauf sofort im Experimentierjournal eintragen.
    - **Entscheid 3.12. (Abschnitt 20 im Notebook):** an ResNet18, je ein Faktor gegenüber der Startkonfiguration: Seed-Wiederholung (misst den Zufall), Geschlecht als Zusatz-Input, Augmentation aus, 128 statt 224 Pixel, ohne ImageNet-Vortraining. Dazu das eigene CNN auf 60 Epochen verlängert und zum Schluss eine Kombination der Faktoren, die geholfen haben.
    - **Entscheid 16.12. (20i):** Nur das Geschlecht hat geholfen. Darum 20c bis höchstens 50 Epochen fortgesetzt (`resnet18_kombi`, Val-MAE 8.52) = beste Variante.

### Phase 4 – Auswertung (9.–14.12.)

- [x] **10. Performancevergleich** (2 h, Raster 8)
    - Tabelle: Baseline, ResNet18, eigenes CNN, beste Variante, jeweils MAE auf dem **Test-Set**. Das Test-Set erst hier zum ersten Mal verwenden.
    - Lernkurven nebeneinander und interpretieren.
- [x] **11. Fehleranalyse** (3 h, Raster 10)
    - Vorhersage gegen echtes Alter plotten.
    - MAE pro Altersgruppe und pro Geschlecht (Fairness, Woche 7). Bestätigt sich die Vermutung zu den Rändern?
    - Die 10 schlechtesten Vorhersagen als Bilder zeigen und mögliche Ursachen diskutieren.
- [x] **12. Bonus: Grad-CAM** (2 h, Raster 11)
    - Zeigen, auf welche Bildbereiche das Netz schaut, z.B. Wachstumsfugen oder Handwurzel.

### Phase 5 – Abschluss (15.–17.12.)

- [ ] **13. Journal und Notebooks fertigstellen** (4 h)
    - Alle Markdown-Texte und Begründungen prüfen, Fazit schreiben.
    - Jedes Notebook einmal mit *Restart & Run All* durchlaufen lassen, Outputs stehen lassen.
    - Repository öffentlich schalten, Link testen, auf Moodle abgeben.
- [ ] **14. Puffer** (4 h) für Colab-Abbrüche, Fehler und Fragen aus der Q&A-Stunde am 16.12.

## Notebook-Struktur und Experimentierjournal

Wir geben **ein einziges Notebook** ab (`notebooks/rsna_bone_age.ipynb`). Die Abschnitte folgen der Reihenfolge des Bewertungsrasters:

| Teil | Inhalt | Rasterpunkte | Läuft in |
| --- | --- | --- | --- |
| Daten | Datensatzanalyse, Split, Metriken, Loss, Baseline, Verkleinern der Bilder | 1, 2, 3, 5 | lokal (VS Code) |
| Training | Dataset, Augmentation, Trainingsloop, ResNet18, eigenes CNN, Parameterstudien, Journal | 4, 6, 7, 9 | Colab (GPU) |
| Auswertung | Vergleich auf dem Test-Set, Fehleranalyse, Fairness, Grad-CAM, Fazit | 8, 10, 11 | Colab (GPU) |

Das Experimentierjournal ist eine Tabelle am Ende des Trainingsteils. Nach jedem Lauf kommt eine Zeile dazu:

| Nr. | Datum | Modell | Was geändert? | Erwartung | Val-MAE (Monate) | Erkenntnis |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 30.11. | ResNet18 | Startkonfiguration | deutlich besser als Baseline |  |  |

Regeln für die Zusammenarbeit:

- Vor jedem Abschnitt eine Markdown-Zelle: Was machen wir und warum?
- Nach jedem Plot eine Markdown-Zelle: Was sehen wir?
- Wer gerade am Notebook arbeitet, sagt es dem anderen. Vorher `git pull`, danach committen und pushen. So gibt es keine Konflikte im Notebook.

## Risiken, Colab-Tipps und offene Fragen

Das grösste Risiko ist die begrenzte Colab-GPU-Zeit in Phase 3. Deshalb trainieren wir früh und speichern jedes Zwischenergebnis.

| Risiko | Was wir dagegen tun |
| --- | --- |
| Colab bricht ab oder GPU-Kontingent ist aufgebraucht | Checkpoints nach jeder Epoche in Drive. Experimente auf mehrere Tage verteilen. Notfalls auf 128 px oder einen Teil der Daten reduzieren. |
| Laden der Bilder ist langsam | ZIP der verkleinerten Bilder zu Beginn jeder Sitzung von Drive nach `/content` kopieren und dort entpacken, nicht direkt aus Drive lesen. |
| Ergebnisse nicht vergleichbar | Fester Seed, derselbe `split.csv`, nur ein Faktor pro Experiment geändert. |
| Konflikte im Notebook | Immer nur eine Person bearbeitet ein Notebook, vorher `git pull`. |
| Zeitdruck vor der Abgabe | Interne Deadline 17.12. abends, 4 h Puffer, Bonus Grad-CAM nur, wenn Schritte 1–11 fertig sind. |

Fragen an den Dozenten, am besten am 25.11. im Unterricht:

- [ ] Gibt es für die «vorgegebene Struktur» des Notebooks eine Vorlage auf Moodle, oder reicht die Gliederung nach dem Bewertungsraster?
- [x] Ist eine Abgabe mit drei Notebooks in Ordnung, oder soll es ein einziges sein? → **Ein einziges Notebook** (Entscheid 2.12.).
- [ ] Reicht beim eigenen CNN ein kleines Netz, das schlechter ist als ResNet18, solange es begründet und analysiert ist?
