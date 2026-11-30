# NLP Training Course

A hands-on repository documenting my journey learning **Natural Language Processing (NLP)** from the ground up. Each day combines guided labs with independent exercises, and every notebook is written to be run end-to-end — all outputs visible, all concepts built from first principles.

I'm working through this course to understand how machines actually process human language: starting from raw strings and regex, moving through classical statistics and machine learning, and eventually reaching modern Transformer-based models. Rather than only reading theory, I rebuild every concept by hand before reaching for a library — so the formulas and pipelines are never a black box.

---

## 📖 What This Repository Is

This is my personal learning log and working codebase for an NLP training course. It contains:

- **Guided labs** — practical sessions introducing each day's core concepts.
- **Independent exercises** — realistic scenarios where I apply the day's material on my own.
- **Reflection notes** — short write-ups on what worked, what failed, and why.

The notebooks are organized by day, and each day builds on the previous one. The goal is a complete, runnable record of my progress from "text is just characters" to "here's a working NLP pipeline."

---

## 🎯 What I'm Learning

The course follows a deliberate progression:

**Rules → Statistics → Neural Networks → Transformers**

Each stage exists because the previous one hits a wall. I'm learning not just *how* to use each technique, but *why* it was invented — what problem the next generation of methods solved that the last one couldn't.

Along the way I'm building fluency in:

- Text preprocessing for **both English and Arabic** (a focus of this course)
- Tokenization, normalization, and handling of Arabic-specific challenges like diacritics and rich morphology
- Feature extraction and frequency analysis
- Rule-based classifiers and their limitations
- Evaluation metrics — accuracy, precision, recall, F1, and the confusion matrix
- The transition from hand-written rules to learned models

---

## 🗂️ Repository Structure

```
NLP-Training-Course/
│
├── Day1/
│   ├── Day1_Lab1_Python_for_Text.ipynb
│   ├── Day1_Lab2_Text_Analyzer.ipynb
│   ├── Day1_Lab3_Evaluation_Metrics.ipynb
│   └── Day1_Exercise.ipynb
│
└── README.md
```

More days will be added as I progress through the course.

---

## ✅ Day 1 — Python for Text

Day 1 establishes the foundation: **treating text as data using pure Python**. No heavy libraries, no shortcuts — just strings, regex, and careful counting.

**What I covered:**

- **String fundamentals** — slicing, case conversion, splitting, replacing, and membership checks, in both English and Arabic.
- **Arabic text specifics** — discovering that diacritics are separate characters, so `كتب` and `كَتَبَ` are different strings to the computer. My first real lesson in why normalization matters.
- **File I/O with UTF-8** — reading and writing text files safely, which is essential for Arabic.
- **Counting characters, words, and sentences** — comparing `split()` against the regex `\w+`, and building a sentence splitter that handles `.`, `!`, `?`, and the Arabic `؟`.
- **A regex trap** — seeing that `\w+` silently drops Arabic diacritics, and learning how to preserve them with `[\w\u064B-\u0652]+`.
- **Word frequencies** — first by manually building a dictionary, then with `collections.Counter`, plus a bar chart of the top 10 words.
- **Tokens vs. types** — the distinction between all word occurrences and distinct words, leading into lexical diversity.

**Then I built a reusable analyzer** — small single-purpose functions (`clean_text`, `tokenize_words`, `split_sentences`, `detect_script`, `analyze_text`) forming the skeleton of a real NLP pipeline:

```
raw text → clean → tokenize → extract features → report / decision
```

**And a rule-based sentiment classifier** — counting positive and negative words from fixed lists. Running it on 12 reviews showed exactly where rules break: **negation** ("Not bad at all"), **inverted negation** ("This was not good"), and **sarcasm** ("Great, another update that deletes my files"). This was the clearest motivation yet for moving beyond hand-written rules.

**Finally, evaluation metrics — by hand.** I computed the confusion matrix (TP, FP, FN, TN) for a toy spam filter, derived accuracy, precision, recall, and F1 from the raw formulas, handled the division-by-zero edge case, and then confirmed every number with `scikit-learn`. The key lesson: accuracy alone can lie, especially when classes are imbalanced.

**The independent exercise** tied it all together in a "City Messages Assistant" scenario — file handling, counting functions, top-words-without-stop-words, an extended bilingual analyzer, and a keyword spam detector with metrics computed manually and verified with sklearn.

---

## 🧠 Key Takeaways So Far

- **Text is data — but messy data.** Encoding, diacritics, punctuation, and tokenization all require deliberate choices. Arabic makes this especially visible.
- **Small functions win.** Single-purpose functions are testable, reusable, and become the backbone of every later pipeline.
- **Rules are a starting point, not a solution.** The sentiment classifier's failures on negation and sarcasm showed concretely why learned models are necessary.
- **Metrics are not optional.** Computing TP/FP/FN/TN by hand gave me a mental model I'll reuse from TF-IDF to BERT.
- **Accuracy can deceive.** A model that always predicts the majority class can score 90% while catching nothing.

---

## 🛠️ Tools & Environment

- **Python 3** — standard library (`re`, `collections.Counter`)
- **pandas** — for tidy comparison tables
- **matplotlib** — for frequency charts
- **scikit-learn** — introduced only for metric verification in Lab 3
- **Jupyter / Google Colab** — all notebooks run in either environment

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/NLP-Training-Course.git
   ```
2. Open any notebook in **Jupyter** or **Google Colab**.
3. Run all cells so every output is visible:
   - **Colab:** `Runtime → Run all`
   - **Jupyter:** `Kernel → Restart & Run All`

Each notebook is self-contained and creates its own sample text files on first run — no external data needed.

---

## 🚀 What's Next

I'll keep adding days as I progress through the course — from preprocessing and classical machine learning, through word embeddings and neural networks, to Transformers and modern NLP. Each day will follow the same structure: guided labs, an independent exercise, and a short reflection on what I learned.

This repository is both my study log and my working codebase. If you're learning NLP too, feel free to browse, run the notebooks, or open an issue with questions or suggestions.

---

## 📬 Contact

- **GitHub:** [@your-username](https://github.com/your-username)
- **LinkedIn:** [Your Name](https://linkedin.com/in/your-profile)

---

*⭐ If you find this useful, a star is always appreciated — and if you're on a similar learning path, I'd love to connect.*
