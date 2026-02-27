# UNBench Task 3 Reproduction and Robustness Analysis

## 1. Project Overview

This repository reproduces **Task 3** from the UNBench project:  
predicting whether a United Nations Security Council draft resolution will be adopted (binary classification: 1 = adopted, 0 = rejected).

The goal of this project is:

- To reproduce the baseline performance reported in the repository.
- To evaluate robustness under alternative evaluation conditions.
- To analyze the impact of class imbalance on reported metrics.

This repository contains only the reproduction and modification code for Task 3.  
The original UNBench repository can be found at:

> https://github.com/yueqingliang1/UNBench

---

## 2. Reproduction Target

Task 3 is formulated as a binary classification problem:

Input:
- Draft resolution text

Output:
- 1 = adopted
- 0 = rejected

Evaluation metrics:
- Accuracy
- Balanced Accuracy
- Precision
- Recall
- F1-score
- AUC
- Confusion Matrix

---

## 3. Experimental Setup

### Environment

Python 3.11+

### Install dependencies

```bash
pip install -r requirements.txt