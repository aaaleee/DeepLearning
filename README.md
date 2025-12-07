# Deep Learning Final Project: SMS Spam message detection

### Problem and Dataset Description
For this project I'll be building models to detect Spam SMS messages based of a dataset from Kaggle called 'SMS Spam Collection Dataset'. It's a set of SMS tagged messages that have been collected for SMS Spam research. It contains one set of SMS messages in English of 5,574 messages, tagged acording being ham (legitimate) or spam.

The dataset needs a bit of cleaning, the encoding is not utf-8, and the csv seems to be broken because they used commas as separators and the text messages also contain commas, but all of that is fixable with a bit of manual work (string replacements). Other than that, it's a simple dataset containing 2 columns, one for the spam/ham labels, and one for the messages.

### Goal
Train two different neural networks to detect spam and then compare their performance, then pick the best performing one and perform hyperparameter tuning to try and increase performance even more.

The two models I'll build are based on Term Frequency - Inverse document frequency, and Random Embeddings. I'll expand on these two in the model training section.

### Notebook
The notebook in this repositoty contains all the work, from data loading to conclusions. I'm also uploading two versions of the dataset, the clean one and the one that needs preprocessing before even loaded into a dataframe