## Summary

![LDA image](http://nlpx.net/wp/wp-content/uploads/2016/01/LDA_image2.jpg)

[Latent Dirichlet Allocation](https://en.wikipedia.org/wiki/Latent_Dirichlet_allocation) (LDA) is a topic model, used to represent the topics "occurring" in data, which is usually a collection of documents.

Our LDA implementation can be used to develop a model based on NGO Project Summaries (or other text). 
The different "clusters", or topics, of the LDA model should be representative of the variety of types of NGOs. 

## Implementation
### Background 

Like most implementations of LDA, ours is [unguided / unsupervised](https://en.wikipedia.org/wiki/Unsupervised_learning), which is to say that the model's topics are based off of input data (i.e. NGO Project Summaries), not by direct input or influence of the user.

We used Gensim's [LDA Multicore Module](https://radimrehurek.com/gensim/models/ldamulticore.html) for the creation of the model itself.

### Specifics 

We wrote our Unguided LDA implementation in the form of a Python class titled `NGOUnguidedLDA`, which can build an LDA model representing NGO topics in the following manner: 

* After initial pre-processing of the text of each NGO used in training data, a `training_dict` is created containing the most significant words appearing in the training data. The designation of "significant" words is not based on frequency alone; these words also cannot appear in _too much_ of the training data. Why? Because if a word were to appear in the majority of NGO summaries, that word serves little purpose in helping differentiate these NGOs and form clusters.
* Second, asdf (forming BOW corpus; mention optional TF-IDF corpus, further details below) 
* asdf (LDA model created)

Testing functionality built into the NGOUnguidedLDA class is detailed in the Usage section.

### TF-IDF

[TF-IDF](https://en.wikipedia.org/wiki/Tf–idf) refers to term-frequency-inverse document frequency, which will be used to reflect a word's importance to the projects it belongs to.

TF stands for Term Frequency, and IDF stands for Inverse Document Frequency, which calculates the weight of "rare" words in the corpus; a word that rarely occurs in the corpus (increasing its significance to the documents it DOES belong to) will have a high IDF score. TF-IDF is the product of these two calculations.

Benefits of using TF-IDF include providing weight to uncommon words in overall corpus, increasing their significance for classifying the projects they belong to.

## Usage

- include stuff about printing topics, testing the LDA model here

### NLTK
In order to use the NGOUnguidedLDA class, it may be necessary to use the NLTK Downloader to obtain “stopwords,” “WordNetLemmatizer,” and other resources from the Natural Language Tool Kit. For more information, please see the NLTK documentation on [Installing NLTK data](https://www.nltk.org/data.html).

### Basic functionality 

(Code Markdown)

(link Jupyter Notebook)

(Include saving of LDA Model from lda_main.py)

## Application

## Findings & Conclusions

### Necessity of Clean Text

(introduce suggestion / potential strategy of when to use clusterers vs classifiers)

### Possible Need for Guided / Semi-Supervised LDA

(something something, link Guided LDA article)