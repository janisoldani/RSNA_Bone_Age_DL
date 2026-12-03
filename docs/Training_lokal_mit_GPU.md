# Training lokal mit NVIDIA-GPU (Gaming-PC)

Anleitung, um das Training (ab Abschnitt 16) auf einem Windows-PC mit NVIDIA-Grafikkarte statt in Colab laufen zu lassen. Getestet für eine **GeForce RTX 2060 SUPER (8 GB)**.

**Warum:** In Colab bekommt man mit dem Gratis-Konto nicht immer eine GPU, und ohne GPU dauert eine ResNet18-Epoche rund 47 Minuten statt unter einer Minute. Mit der eigenen Grafikkarte gibt es kein Kontingent und keine Abbrüche.

Das Notebook erkennt von selbst, dass es lokal läuft (`Umgebung: lokal`), und nimmt die GPU, wenn PyTorch sie findet. Am Code muss nichts geändert werden.

## Einmalig einrichten

### 1. Voraussetzungen

- **NVIDIA-Treiber aktualisieren:** über die NVIDIA App oder [nvidia.com/drivers](https://www.nvidia.com/drivers). Die PyTorch-Version mit CUDA 13.2 braucht einen aktuellen Treiber (getestet mit 610.88).
- **Git für Windows** und **Python 3.11** installiert. Prüfen in PowerShell:

```powershell
git --version
py -3.11 --version
```

- **VS Code** mit den Erweiterungen *Python* und *Jupyter*.

### 2. Repository klonen und Umgebung einrichten

PowerShell im Ordner öffnen, in den das Projekt soll:

```powershell
git clone https://github.com/janisoldani/RSNA_Bone_Age_DL.git
cd RSNA_Bone_Age_DL
py -3.11 -m venv .venv
.venv\Scripts\activate
pip install torch==2.15.0 torchvision==0.29.2 --index-url https://download.pytorch.org/whl/cu132
pip install -r requirements.txt
```

- Meldet `activate` einen Fehler wegen Skripten: einmal `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` ausführen und `activate` wiederholen.
- PyTorch **zuerst** installieren, wie oben. Sonst installiert `requirements.txt` die CPU-Version.
- Der Index muss `cu132` sein: Unter `cu130` gibt es `torch==2.15.0` nicht.

### 3. Prüfen, ob PyTorch die GPU sieht

```powershell
python -c "import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.get_device_name(0))"
```

Erwartet:

```
2.15.0+cu132 True NVIDIA GeForce RTX 2060 SUPER
```


### 4. Bilder holen

`data/split.csv` ist schon im Repository. Es fehlen nur die verkleinerten Bilder:

1. `bilder_256.zip` aus Google Drive (`Meine Ablage/RSNA_Bone_Age/`) herunterladen.
2. Die Datei in den Ordner `data\` im Repository legen.
3. In PowerShell im Repository-Ordner entpacken:

```powershell
Expand-Archive data\bilder_256.zip -DestinationPath data
```

4. Kontrolle: Es muss `data\bilder_256\1377.png` geben.

**Nicht** «Alle extrahieren» im Explorer verwenden: Das legt einen Ordner zu viel an (`data\bilder_256\bilder_256\`).

Ordner und ZIP sind in `.gitignore` und landen nicht im Repository.

### 5. Angefangene Läufe aus Colab übernehmen

Damit ein Lauf, der in Colab begonnen hat, beim letzten Stand weitermacht statt von vorne:

1. In Google Drive den Ordner `RSNA_Bone_Age/checkpoints/` öffnen.
2. Die Dateien des Laufs herunterladen, z. B. `resnet18_start_letztes.pt` und `resnet18_start_bestes.pt`.
3. Im Repository einen Ordner `checkpoints\` anlegen (auf derselben Ebene wie `data\` und `notebooks\`) und die Dateien hineinlegen.

`checkpoints/` ist in `.gitignore`. Die Checkpoints liegen lokal also nur auf diesem PC.

### Checkpoints zwischen Rechnern abgleichen

Checkpoints werden **nicht** automatisch abgeglichen: Colab speichert in Google Drive (`RSNA_Bone_Age/checkpoints/`), lokal landen sie in `checkpoints\` des jeweiligen PCs. Fehlt ein Checkpoint, trainiert `trainiere` den Lauf **von vorne**. Das kostet Zeit und in Colab knappe GPU-Zeit.

- **Vor dem Training** (auf jedem Rechner und in Colab): Prüfen, ob alle Checkpoints der bisherigen Läufe da sind. Die Übersicht steht im Projektlog unter «Checkpoints».
- **Nach dem Training** lokal: die neuen oder geänderten `.pt`-Dateien nach Google Drive in `RSNA_Bone_Age/checkpoints/` hochladen (vorhandene ersetzen).
- **Nach dem Training** in Colab: die neuen Dateien aus Drive auf die PCs herunterladen, die weitertrainieren.
- Danach die Übersicht im Projektlog nachführen.

Google Drive ist die gemeinsame Ablage. Dort soll immer der neueste Stand aller Läufe liegen.

## Training starten

1. **Vorher immer `git pull`**, damit das Notebook aktuell ist:

```powershell
cd RSNA_Bone_Age_DL
git pull
```

2. Den Projektordner in VS Code öffnen, dann `notebooks/rsna_bone_age.ipynb`.
3. Oben rechts den Kernel **`.venv` (Python 3.11)** wählen.
4. In die erste Code-Zelle von **16a** klicken und im Menü «…» der Zelle *Execute Cell and Below* wählen. Die Abschnitte 1–15 **nicht** ausführen, sie brauchen die Originalbilder (9 GB).
5. Kontrolle in der Ausgabe von 16a:

```
Umgebung: lokal
Gerät: cuda (NVIDIA GeForce RTX 2060 SUPER)
```

Steht dort `Gerät: cpu`, den Lauf abbrechen und Schritt 3 prüfen.

**Dauer:** Lokal laden die Bilder ohne Hintergrundprozesse (Worker), das dauert rund 33 Sekunden pro Epoche. Eine Epoche dauert darum etwa 40–60 Sekunden. Die genaue Zahl steht nach der ersten Epoche in der Ausgabe.

**Während des Trainings:** Den PC nicht in den Energiesparmodus gehen lassen. Bricht ein Lauf trotzdem ab, die Zellen ab 16a nochmals ausführen. `trainiere` setzt beim letzten Checkpoint fort.

## Danach: Ergebnisse ins Repository

1. Notebook in VS Code speichern (Strg+S).
2. In PowerShell im Repository-Ordner:

```powershell
git pull
git add notebooks/rsna_bone_age.ipynb
git commit -m "Training lokal: <was gelaufen ist>"
git push
```

3. Neue Checkpoints nach Google Drive hochladen (siehe «Checkpoints zwischen Rechnern abgleichen»).

**Wichtig:** Solange auf dem Gaming-PC trainiert wird, ändert niemand sonst das Notebook. Sonst gibt es zwei Versionen derselben Datei, die sich nicht einfach zusammenführen lassen.

## Häufige Probleme

| Problem | Lösung |
| --- | --- |
| `torch.cuda.is_available()` gibt `False` | Treiber aktualisieren. Prüfen, ob wirklich die CUDA-Version installiert ist (`torch.__version__` endet auf `+cu132`, nicht auf `+cpu`). |
| `AssertionError: Bilder oder split.csv unvollständig` | Bilder nicht oder im falschen Ordner entpackt (Schritt 4). |
| `CUDA out of memory` | Andere Programme schliessen, die die GPU brauchen (Spiele, Browser mit Videos). Hilft das nicht, Bescheid geben: Dann verkleinern wir die Batchgrösse. |
| Kernel `.venv` erscheint nicht in VS Code | VS Code neu starten oder *Python: Select Interpreter* → `.venv\Scripts\python.exe` wählen. |
| Lauf beginnt bei Epoche 1 statt beim letzten Stand | Checkpoints fehlen oder liegen im falschen Ordner (Schritt 5). |
