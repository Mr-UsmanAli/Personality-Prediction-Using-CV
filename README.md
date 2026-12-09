# 🧠 Personality Prediction from CVs

<p>
  <img src="https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/scikit--learn-Logistic%20Regression-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn">
  <img src="https://img.shields.io/badge/GUI-Tkinter-4b5563" alt="Tkinter">
</p>

A desktop app that helps with candidate screening. It **parses an applicant's CV** and **predicts their personality type** from Big-Five (OCEAN) trait scores.

## How it works

1. The applicant enters their name, age and gender, uploads a CV, and rates themselves on the five OCEAN traits: **O**penness, **C**onscientiousness, **E**xtraversion, **A**greeableness, **N**euroticism.
2. The CV is parsed with [`pyresparser`](https://github.com/OmkarPathak/pyresparser) to extract name, email, phone, skills, degree and experience.
3. A **multinomial logistic regression** model trained on `DATASET.csv` predicts a personality class: *extraverted, serious, dependable, lively* or *responsible*.
4. The app shows the predicted personality alongside the extracted CV details.

## Dataset

`DATASET.csv`: gender, age, the five OCEAN scores (1–10) and a personality label.

## Run it

```bash
git clone https://github.com/Mr-UsmanAli/Personality-Prediction-Using-CV.git
cd Personality-Prediction-Using-CV
pip install pandas numpy scikit-learn nltk pyresparser
python -m spacy download en_core_web_sm
python main.py
```

## Tech stack

Python · scikit-learn · pandas · NLTK / spaCy (via pyresparser) · Tkinter

## Report

A full project report is included as [`.report.pdf`](.report.pdf).
