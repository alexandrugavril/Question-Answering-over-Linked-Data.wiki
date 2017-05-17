Welcome to the Question-Answering-over-Linked-Data wiki!

To run the project: python Tagger.py

# Tagger.py
Prerequisites:
* **nltk**: _pip install -U nltk_
* **sklearn_crfsuite**: pip install -U sklearn_crfsuite
* **untangle**: pip install -U untangle
* **argparse**: pip install -U argparse

Using nltk: 
* Open a python console and run:
_import nltk_

_nltk.download_gui()_

**Move to the All packages tab**

**Download punkt (Punkt Tokenizer Models)**

usage: Tagger.py 

Needs either the folder path to the Gate annotations xmls, or the pickle with the full data set (included in the repository)

_e.g. Tagger.py  

# lstm.py

Prerequisites:
pytorch (Python 3.5)

run python lstm.py