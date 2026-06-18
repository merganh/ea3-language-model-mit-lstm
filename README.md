# EA 3: Language Model mit LSTM

Einsendeaufgabe 3, TH Lübeck, Sommersemester 2026.

Eine einseitige Web-App, die mit [TensorFlow.js](https://js.tensorflow.org/) ein
gestapeltes **LSTM-Sprachmodell** zur **Wortvorhersage (Next Word Prediction)**
trainiert. Datengrundlage sind drei gemeinfreie Märchen der Brüder Grimm. Über
die Oberfläche lässt sich Text eingeben, das wahrscheinlichste nächste Wort (bzw.
die Top-10) anzeigen, einzeln oder automatisch fortschreiben und das Netz
zurücksetzen. Ein vortrainiertes Modell wird initial geladen, sodass Vorhersagen
ohne Wartezeit verfügbar sind.

## Live-Demo

Öffentlich erreichbar unter:
<https://merganh.github.io/ea3-language-model-mit-lstm/>

## Lokal ausführen

Wegen CORS-Restriktionen (Modell- und Korpusdateien werden via `fetch` geladen)
muss die Seite über einen lokalen Server geöffnet werden, nicht über `file://`:

```bash
python3 -m http.server 8000
# dann im Browser: http://localhost:8000
```

## Deployment via GitHub Pages

Im Repo liegt ein Workflow unter `.github/workflows/pages.yml`, der die Seite bei
jedem Push auf `main` automatisch nach GitHub Pages deployt. Einmalig im Repo
unter **Settings → Pages → Build and deployment → Source** `GitHub Actions`
wählen.

## Aufbau

- `index.html` – gesamte Anwendung in einer Datei (HTML, CSS, JS inline)
- `pretrained/` – wird beim ersten Seitenaufruf geladen
  - `model.json` + `model.weights.bin` – das vortrainierte LSTM
  - `lm-meta.json` – Vokabular und Hyperparameter
  - `corpus.txt` – der Trainingstext (drei Grimm-Märchen)

## Modell

Embedding (64) → 2× LSTM (je 100 Units) → Dense-Softmax über das Vokabular.
Loss: (Sparse) Categorical Cross-Entropy, Optimizer: Adam (Lernrate 0.01),
Batch-Size 32, Kontextfenster 5 Tokens.

## Abhängigkeiten

Kein Build-Schritt:

- TensorFlow.js 4.22 (über jsDelivr)
- Chart.js 4.4.7 (über jsDelivr)

## Bedienung

- **Vorhersage** – zeigt die wahrscheinlichsten nächsten Wörter mit
  Wahrscheinlichkeiten; ein Klick auf einen Vorschlag hängt ihn an und sagt neu vorher.
- **Weiter** – übernimmt das wahrscheinlichste Wort.
- **Auto** – generiert bis zu 10 Wörter, mit **Stopp** abbrechbar.
- **Reset** – leert den Text und setzt das Netz auf das vortrainierte Modell zurück.

Im Panel „Entwicklung" lassen sich Hyperparameter ändern, das Modell neu
trainieren (mit Live-Loss-Kurve), als Datei speichern/laden und der Cache leeren.
