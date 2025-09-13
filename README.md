# Sentiment_Analysis_for_Financial_News
The objective of this task is to build a text classification model that categorizes financial news articles into three sentiment classes: positive, negative, and neutral. The input of the model is the textual content (column content), and the output is the sentiment label (column sentiment).

The workflow includes:


Data preprocessing: text normalization (lowercasing, punctuation removal, stopwords removal, stemming), vocabulary construction, and conversion of texts into token ID sequences.


Model construction: starting with a baseline RNN architecture consisting of an embedding layer, RNN layers, and fully connected layers for classification.


Training and evaluation: splitting the dataset into train/validation/test sets (7:2:1 ratio), and using CrossEntropy Loss with Adam optimizer. Performance is evaluated using loss and accuracy.


In addition to the vanilla RNN, we extend the experiments with more advanced architectures:


LSTM (Long Short-Term Memory): addresses the vanishing gradient problem and captures long-term dependencies more effectively.


GRU (Gated Recurrent Unit): a simplified version of LSTM with fewer parameters, offering computational efficiency while maintaining strong performance.


Transformer: leverages self-attention mechanisms to capture global semantic relationships in text, often outperforming recurrent models in NLP tasks.


The goal is to compare the performance of these models on the same dataset and analyze their strengths and weaknesses in financial sentiment analysis.
