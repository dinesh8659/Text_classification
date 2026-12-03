# Text Classification: SMS Spam Detection with spaCy

A notebook that classifies SMS messages as spam or legitimate ("ham") using spaCy.

## Dataset

The [SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection): 5,572 English messages labeled as `ham` or `spam`.

## Key points

- The data is imbalanced: about 86% of messages are ham. Because of that, the notebook uses **recall** as the main metric instead of accuracy.

## Stack

Python, spaCy, pandas

## Run it

Open `TextClassificationSpacy_lab01.ipynb` in Google Colab. The notebook reads the dataset from Google Drive.
