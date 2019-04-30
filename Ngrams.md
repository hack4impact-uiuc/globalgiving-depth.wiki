## Summary
N-grams are essentially ways of grouping words together - for example, a unigram is a single word, a bigram is two words, and a trigram is three words.

![n-gram](https://i.stack.imgur.com/8ARA1.png)

Utilizing n-grams for text analysis can be useful as it takes into account words paired together (when n > 1), not just individual words - allowing for associations to come to light that may not have with a unigram model.  In our first exploration of GlobalGiving's problem, one of our thoughts was to take advantage of n-grams to find associations with text. While we did not end up pursuing this direct route of classification, we did utilize unigrams and bigrams in our [Stochastic Gradient Descent](https://github.com/hack4impact-uiuc/globalgiving-depth/wiki/Stochastic-Gradient-Descent-(SGD)-Classifier) model.

The code we have for n-grams is more of a processing tool that formats an NGO's data into pandas DataFrames.