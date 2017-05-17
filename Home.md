Welcome to the Question-Answering-over-Linked-Data wiki!

To run the project: python Tagger.py
Prerequisties:
Word2Vec: https://drive.google.com/file/d/0B7XkCwpI5KDYNlNUTTlSS21pQmM/edit
nltk: pip install -U nltk
sklearn_crfsuite: pip install -U sklearn_crfsuite
untangle: pip install -U untangle
argparse: pip install -U argparse
Using nltk:

Open a python console and run: import nltk
nltk.download_gui()

Move to the All packages tab

Download punkt (Punkt Tokenizer Models)

usage: python Tagger.py 
Needs either the folder path to the Gate annotations xmls, or the pickle with the full data set. (Its included in the repository)

To Train the LSTM: 
You need to install pytorch (Python 3.5)
