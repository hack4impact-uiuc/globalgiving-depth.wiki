## Summary
Bag of words is a statistical method of classifying documents based off the frequency and relevance of words in a document's text. In this implementation, bag of words is used to classify nonprofit organizations using their website's text. Sample code to run bag of words can be seen in a jupyter notebook in the "classification" file.

![bag of words visual](https://player.slideplayer.com/73/12308913/slides/slide_14.jpg)

Bag of words works in two steps:
1. Generate a dictionary of words with tf-idf scores for each category for the classifier to reference
2. Use the bag of words algorithm to classify organizations by counting/scoring the words contained in the website's text. The highest scored categories are the predicted classifications given to the organization.

## What is TF-IDF?
Tf-idf is a weighting scheme that assigns each term in a document a weight based on its term frequency (tf) and inverse document frequency (idf). Tf-idf is especially valuable in the bag of words algorithm to increase the accuracy of its predictions by scoring words in an organization's text with a weighted score accounting for its relevance to each category, rather than simply summing the number of words that appear in each category.

* For example, the word "peacock" is more rare compared to the word "girl" across all categories. This rarity is accounted for by the "idf" in tf-idf scoring to make clear that it is a stronger indicator of a specific category, which in this case would be animals. 
* The word "peacock" would also be more common in websites with the theme "animal", rather than "economic development", accounted for by the "tf" in tf-idf scoring to indicate that multiple occurences of the same word in a given category will incline a prediction of that category.

## Why bag of words?
Following occam's razor, sometimes the simplest implementation is the best one. Thus, we decided to test bag of words as one of the many classification methods to classify non-profit organizations with surprising results: the highest f1 score of all the methods tested (0.538).

## How we implemented bag of words
In our implementation, we generated a dictionary by web-scraping text from each organization's websites (listed as testing.json in the repo for running on jupyter notebook) and compiling the words from each websites into their classified categories given by Global Giving's database, complete with a tf-idf score. For example, if an NGO was classified as "Education" and "Women and Girls", the text on the website would be extracted and placed into those categories in the dictionary.

Using that dictionary, we could then classify organizations using the algorithm. To test it's accuracy, we used Global Giving's dataset and did a 80/20 split of 80% of the organizations being used to train the dictionary and the remaining 20% to test classification on.

### Methods
`get_words(text)`: Cleans raw text from websites.

`set_up_training_data(dataset)`: Prepares a dataset to be fit to the classifier.

Class methods:

`__init__(self, train_data: dict, dict_data: dict)` : Initializes the classifier, loading training data and dictionary

`predict_set(self, testing_data: dict)` : Predicts a given set of organizations

`save_predictions(self, output_file: str)` : Saves the predictions made into a json file

`load_predictions(self, predictions: dict)` : Loads predictions from a file into the classifier

`get_predictions(self)`: Returns the currently stored/made predictions

`predict_org(self, text: str)` : Predicts a single organization based off a given test

`get_f1_score(self)`: Returns the f1 score of the classifier for a given dataset

`load_targets(self, target_data: dict)` : Loads testing targets to test accuracy of BOW

## Important note:
In this current implementation, bag of words predicts the 6 highest scored themes to give a broad understanding of the organizations mission, as well as the highest f1 score. Ultimately, this number is arbitrary and can be changed. Several methods were tested to predict themes, including predicting themes scored higher than an arbitrary mathematically calculated threshold or themes containing a percentage of relevant words higher than an arbitrary threshold (ex. 50% or more of words being from education). However, these proved to be ineffective as they either produced a poor f1 score or were simply to difficult to produce consistent f1 scores.

## File Structures
### Training.json
A file containing training data for the classifiers, pulled directly from Global Giving's API.

Format:
The training data objects contain the following fields:

* "themes" : dictionary of possible theme classifications and it's corresponding index
* "targets" : list of lists of the correct themes for each organization by index
   * Example: if `targets[0][2] == 1`, then organization 0 has a positive predicted theme 2 (Education)
   * Example: if `targets[0][3] == 0`, then organization 0 has a negative predicted theme 3 ()
* "urls" : list of urls of each organization in global giving's database
* "text" : list of text scraped from the organization's website
Each index in "targets", "urls", and "text" corresponds to the same organization across all lists.

Format: 
```
{
    "themes" : {
        "education" : 1,
        ...
    },
    "targets" : [
        [3, 6, 7, 8, 11, 12],
        ...
    ],
    "urls" : [
        "www.globalgiving.com",
        ...
    ],
    "text" : [
        "a platform to connect donors to non-profit organizations...",
        ...
    ]
}
```

### Dictionary.json
A file containing relevant words with tf-idf scores for each theme in Global Giving's database. A key component in the bag of words classifier, this is necessary to score an organizations' text for classification.

Format:
```
{
   "Education": {
       "word" : (float) tf-idf score,
       ...
   },
   "Children": {...},
   "Women and Girls": {...},
   "Animals": {...},
   "Climate Change": {...},
   "Democracy and Governance": {...},
   "Disaster Recovery": {...},
   "Economic Development": {...},
   "Environment": {...},
   "Microfinance": {...},
   "Health": {...},
   "Humanitarian Assistance": {...},
   "Human Rights": {...},
   "Sport": {...},
   "Technology": {...},
   "Hunger": {...},
   "Arts and Culture": {...},
   "LGBTQAI+": {...},
}
```

### Testing.json
A file containing Global Giving's database for quick testing purposes, pulled directly from Global Giving's API.

### Predictions.json
A file to store the predictions made by the bag of words classifier: a list of lists of the predicted themes by index (given by "themes" from training.json)

Format:
```
[
   [0,0,0,0,1,1,0,0,0,0,0,0,0,0,0,0,0,0],
   ...
]
```

## Use Cases
While the bag of words classifier may not produce an optimal f1-score, it's strengths are in discovering a broad idea of what the organization's mission is by predicting the top themes of an organization, with an accuracy rate of above (when predicting only the top two themes, bag of words correctly predicts at least one of the organizations' themes 87% of the time). In this way, bag of words can be useful to the vetting process by offering Global Giving's team an idea of what new organization's are without explicitly reading their website.


## Final Conclusions and findings
In developing bag of words, we found that it has proven to be the most accurate above various others methods like LDA, SGD, and Naive-Bayes. While higher than the rest, the accuracy rate is still too inaccurate to be used decisively. Thus, the best use of the classifier is to gain a broad idea of the mission of the NGOs to facilitate the vetting process, rather than a decisive classification. However, we recognize that bag of words accuracy can be improved easily with a better generated dictionary and tf-idf scores, and we hope that it can be a useful metric moving forward 