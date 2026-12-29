# IMDb Sentiment Analysis with LSTM
University course project: classifying movie reviews as positive or negative using PyTorch.

## Dataset
stanfordnlp/imdb: 20,000 train / 5,000 validation / 25,000 test

## Results
| Model | Validation accuracy |
|---|---|
| LSTM (length 200) | 77.2% |
| LSTM (length 400) | 83.4% |
| BiLSTM + dropout (length 400) | 85.6% |

**Best model on the test set (BiLSTM):**

| Accuracy | Precision | Recall | F1 |
|---|---|---|---|
| 84.8% | 86.9% | 82.0% | 84.4% |
