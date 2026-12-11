# CSA3007 – Deep Learning CAT-1 Experiments

**Student:** PRANAV K SANTHOSH  
**Registration Number:** 24BAI10159

## Experiments
1. Handwritten Digit Recognition Using ANN (MNIST)
2. Email Spam Classification Using ANN (SMS Spam Collection)
3. House Price Prediction Using ANN (California Housing)
4. Multiclass Flower Classification Using ANN (Iris)
5. Effect of Hidden Layers and Hyperparameters on ANN Performance (Breast Cancer Wisconsin)

## Install
Python 3.10+ is recommended.

```bash
pip install -r requirements.txt
```

## Run
```bash
python experiments/experiment1_mnist_ann.py
```
Replace the filename to run another experiment.

Experiments 1, 3, 4 and 5 load datasets through TensorFlow/scikit-learn. Internet may be needed for the first download.

## Dataset required for Experiment 2
Download the SMS Spam Collection dataset from:
https://archive.ics.uci.edu/dataset/228/sms+spam+collection

Extract `SMSSpamCollection` into this repository's main folder (beside this README), then run:
```bash
python experiments/experiment2_sms_spam_ann.py
```

Metrics can vary between runs. Run the scripts to obtain your actual results; do not report unmeasured values.
