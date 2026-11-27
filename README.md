# name-gender-classifier-neural-network

[![GitHub release (latest by date)](https://img.shields.io/github/v/release/smartlegionlab/name-gender-classifier-neural-network)](https://github.com/smartlegionlab/name-gender-classifier-neural-network/releases)
![GitHub top language](https://img.shields.io/github/languages/top/smartlegionlab/name-gender-classifier-neural-network)
[![GitHub](https://img.shields.io/github/license/smartlegionlab/name-gender-classifier-neural-network)](https://github.com/smartlegionlab/name-gender-classifier-neural-network/blob/master/LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/smartlegionlab/name-gender-classifier-neural-network?style=social)](https://github.com/smartlegionlab/name-gender-classifier-neural-network/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/smartlegionlab/name-gender-classifier-neural-network?style=social)](https://github.com/smartlegionlab/name-gender-classifier-neural-network/network/members)
![Neural Network](https://img.shields.io/badge/neural%20network-MLP-00d2ff)
![From Scratch](https://img.shields.io/badge/from%20scratch-100%25-4fc3f7)
![Pure JavaScript](https://img.shields.io/badge/pure%20JavaScript-ES6-f7df1e)
![Sparse Features](https://img.shields.io/badge/features-2%2C746%20sparse-00e676)
![RU / EN / Translit](https://img.shields.io/badge/languages-RU%20%2F%20EN%20%2F%20translit-ffb74d)
![Mini-batch SGD](https://img.shields.io/badge/optimizer-mini--batch%20SGD-ff7043)
![Live Visualization](https://img.shields.io/badge/live%20visualization-orbs%20%2B%20graphs-b388ff)
![Model Export](https://img.shields.io/badge/model-export%20%2F%20import-00c853)

An interactive **Name Gender Classifier** - a real neural network written from scratch in pure JavaScript (an upgraded port of the Rust project name-gender-nn-rs) that guesses gender from Russian, English or transliterated names.

---

## Overview

This standalone application implements the full training pipeline by hand - forward pass, error backpropagation, weight updates with gradient descent. A **2,746 → 48 → 1** network classifies names in Russian, English, or transliteration using sparse features over a normalized 27-letter alphabet, live in the browser.

---

## Feature summary

- **Networks trained from scratch** in plain JavaScript (sigmoid activation, backpropagation, mini-batch SGD, batch 16, momentum 0.9, LR 0.1).
- **Normalization** - every name is transliterated to latin (Cyrillic to Latin), so Russian, English and translit inputs share one 27-letter alphabet.
- **Sparse features (2,746 inputs)** - letter positions, reversed positions, first letter, final bigram/trigram, patronymic bigram/trigram, length bucket, vowel/consonant buckets, diminutive markers.
- **~750 names** (Russian + English) load automatically; add your own with **+ Is Female** / **+ Is Male**.
- **80/20 split** - **Resplit** reshuffles the train/validation split; the loss graph shows loss, train acc and orange **val acc**.
- **Guess History** - names held in the input for ~1 second are recorded and can be judged right/wrong.
- **Live visualization** - the active input features, hidden neurons, output confidence and the F/M meter.
- **Model persistence** - export / import the trained brain as a JSON file.
- **Responsive layout** - 3-column panels on desktop/landscape, single column in portrait.
- **Built-in Help and About** dialogs.

---

## Getting started

### Run with a local server

The application is split into an HTML file, a stylesheet and a script, so **opening the HTML file directly by double-click will not work** - serve the folder over HTTP:

```bash
python -m http.server 8000
```

then open [http://localhost:8000](http://localhost:8000). Any static server works (for example `npx serve` or a GitHub Pages deployment). No build step, no package manager, and no internet connection is required.

### How to use

1. ~750 names (Russian + English) are loaded - press **Start Training**.
2. Type in Russian, English or translit: **Александра**, **Анна Сергеевна**, **Alexander**.
3. Add your own names with **+ Is Female** / **+ Is Male**.
4. Green loss goes down, blue train acc and **orange val acc** go up. **Resplit** reshuffles the 80/20 split.
5. Keep a name in the input for ~1 sec to record it in the **Guess History**.
6. **Export / Import** saves and loads the trained brain as a JSON file.

---

## Architecture

- **Network**: 2,746 sparse inputs → 48 hidden sigmoid neurons → 1 output (> 0.5 means female).
- **Features**: letter positions, reversed positions, first letter, final bigram/trigram, patronymic bigram/trigram, length bucket, vowel/consonant buckets, diminutive markers.
- **Data**: built-in Russian and English name lists; the 80/20 split is reshuffled by **Resplit**.

An educational demo that shows a small wide network learning the patterns of gendered names, live in the browser.

---

## License

This project is licensed under the **BSD 3-Clause License** - see [LICENSE](LICENSE).

---

**Author:** Alexander Suvorov · **Repository:** [github.com/smartlegionlab/name-gender-classifier-neural-network](https://github.com/smartlegionlab/name-gender-classifier-neural-network)

