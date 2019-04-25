## Summary
[Stochastic gradient descent](https://en.wikipedia.org/wiki/Stochastic_gradient_descent) is a method of optimization that can be used to train models such as linear support vector machines (SVMs) and logistic regression models.  We are using scikit-learn’s stochastic gradient descent classifier as a way to classify an NGO based off of the text scraped from an NGO's website.
### Implementation Specifics
The text from each NGO to train from is put into a `CountVectorizer` with an ngram range of 1 to 2 and a maximum document frequency of .7.  This means that in the [document-term matrix](https://en.wikipedia.org/wiki/Document-term_matrix) generated, using both unigrams and bigrams as terms, and every term with a document frequency greater than .7 is not included in the final matrix.  Then, this matrix is fed into a `TfidfTransformer`, which generates a [tf-idf](https://en.wikipedia.org/wiki/Tf%E2%80%93idf) document-term matrix.  Finally, in order to label an NGO as multiple themes ([multi-label classification](https://en.wikipedia.org/wiki/Multi-label_classification)), we wrap the `SGDClassifier` (using log loss) in a `OneVsRestClassifier`, and feed both the tf-idf document term-matrix and the known assigned themes for each NGO into the classifier.

## Usage (file structures, functions/docstrings, link to jupyter notebook)
### Basic functionality
### File structures
### Functions

## Application (What can you do with this? (examples of how to leverage this on GG side))

## Conclusions and findings