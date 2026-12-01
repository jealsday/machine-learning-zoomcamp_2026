# Homework 8 - Neural Networks and Deep Learning

Solution: [homework.ipynb](homework.ipynb) · Task: [homework.md](homework.md)

History files: [history_baseline.json](runs/reference/history_baseline.json) ·
[history_augmented.json](runs/reference/history_augmented.json)

## Answers

| Question | Answer |
|---|---|
| Q1. Loss | `nn.BCEWithLogitsLoss()` |
| Q2. Trainable parameters | 20073473 |
| Q3. Median baseline `train_accuracy` | 0.81 |
| Q4. Std of baseline `train_loss` | 0.139 |
| Q5. Mean augmented `evaluation_loss` | 0.575 |
| Q6. Mean of last 5 augmented `evaluation_accuracy` | 0.72 |

## How to run

```bash
wget https://github.com/SVizor42/ML_Zoomcamp/releases/download/straight-curly-data/data.zip
sha256sum data.zip
# 9e53453e3017502f22860cb08558f0cdb343e102fb61feab75960616185e7d67
unzip -q data.zip

pip install -r requirements-cpu.txt
jupyter notebook homework.ipynb
```

The notebook calls `reference_train.run()`, which trains 10 baseline epochs and then 10
augmented epochs with the same model and optimizer, and writes both history files to
`runs/reference/`. Training takes about 10 minutes on CPU.

## Environment

CPU only: `torch==2.9.0+cpu`, `torchvision==0.24.0+cpu`. The dataset (`data/`, `data.zip`) is
not committed.

## What I learned

<!-- TODO: write a few lines in my own words -->
