# Fake News & Misinformation Detector

NLP project that classifies a news headline as Real, Fake, or Satire using
TF-IDF features and Logistic Regression, with a Gradio demo.
Course: CS-FUNDAI | Student: Renelle V. Alemios

## Notebook
Open in Colab:
https://colab.research.google.com/github/Renelle24/fake-news-detector/blob/main/fake_news_detector.ipynb
Run Runtime > Restart and run all. The last cell launches the Gradio demo.

## AI Technique
Supervised NLP: TF-IDF (unigrams and bigrams) + Logistic Regression.

## Files
- fake_news_detector.ipynb: master notebook
- headlines.csv: 15,000 sampled headlines (5,000 per class)
- requirements.txt: dependencies
- screenshots/: demo and results images

## Datasets
- ISOT Fake and Real News (Real and Fake headlines)
- News Headlines Dataset for Sarcasm Detection (sarcastic headlines from
  The Onion, used as Satire)
Headlines only, balanced classes, stratified 80/20 split.

## Evaluation
- Final model: Logistic Regression (C=1). Accuracy: [value], Macro F1: [value]
- Model comparison table: [paste the table from Cell 4]
- Confusion matrix: [screenshot or text]
- Why this model: [one or two sentences based on your table]

## Ethics & Bias
- Dataset sources: ISOT Fake and Real News (University of Victoria) and the
  News Headlines Dataset for Sarcasm Detection (Misra), both public on Kaggle.
- Consent/privacy: the data contains published news headlines only, with no
  personal data. The demo does not store any text entered.
- Known bias risks: political topic bias (ISOT is mostly 2016-2017 US
  politics); outlet-style leakage (Real and Fake come from different
  outlets); satire confused with fake; false positives on unconventional
  or minority writing styles. Findings: [from Cells 5 and 6].
- Mitigation steps: headlines-only input, balanced classes, confidence
  scores shown, no auto-blocking, human review required, bias audit
  (top features and name-swap test).
- Censorship vs. safety: wrongly flagged content could suppress legitimate
  speech, so the tool is advisory only.

## Limitations
The model detects writing patterns, not truth, and may not generalize to
new topics, outlets, or time periods.

## References
- Ahmed, H., Traore, I., & Saad, S. (2017). ISOT Fake News Dataset.
- Misra, R. (2022). News Headlines Dataset for Sarcasm Detection.
