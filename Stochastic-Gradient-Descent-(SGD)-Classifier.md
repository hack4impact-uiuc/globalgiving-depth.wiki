## Summary
![Stochastic Gradient Descent](http://blog.datumbox.com/wp-content/uploads/2013/10/gradient-descent.png)

[Stochastic gradient descent](https://en.wikipedia.org/wiki/Stochastic_gradient_descent) is a method of optimization that can be used to train models such as linear support vector machines (SVMs) and logistic regression models.  We are using scikit-learn’s stochastic gradient descent classifier as a way to classify an NGO based off of the text scraped from an NGO's website.
### Implementation Specifics
1. The text from each NGO to train from is put into a `CountVectorizer` with an ngram range of 1 to 2 and a maximum document frequency of .7.  
    * This means that in the [document-term matrix](https://en.wikipedia.org/wiki/Document-term_matrix) generated, using both unigrams and bigrams as terms, and every term with a document frequency greater than .7 is not included in the final matrix. 
2. This matrix is fed into a `TfidfTransformer`, which generates a [tf-idf](https://en.wikipedia.org/wiki/Tf%E2%80%93idf) document-term matrix.  
3. In order to label an NGO as multiple themes ([multi-label classification](https://en.wikipedia.org/wiki/Multi-label_classification)), we wrap the `SGDClassifier` (using log loss) in a `OneVsRestClassifier`, and feed both the tf-idf document term-matrix and the known assigned themes for each NGO into the classifier.

## Usage
### Basic functionality
In general, when using this classifier, you will want to do two main things: `fit` and `predict`.  `fit` trains the classifier so that it is prepared to predict themes for NGOs, while `predict` actually predicts the themes and returns the assignments and probabilities for each assignment.

`fit` takes in data that will result from running `set_up_training_data` on a dataset of proper format (described below).  `predict` takes in data of the same format that `set_up_training_data` does.  We have provided [a sample dataset](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/classification/data.json) of the format we specify for you to test/train the classifier on.

```
train_data, test_data = train_test_split(dataset, test_size=0.2, random_state=42)
formatted_train_data = set_up_training_data(train_data, "formatted_train.json")
classifier = NGO_SGDClassifier()
classifier.fit(formatted_train_data)
probabilities, predictions = classifier.predict(test_data)
```

For an example of how to use this classifier, check out the [Jupyter Notebook](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/classification/SGD_example.ipynb) for more details.

### File structures
The sample dataset that we provide is a JSON file with format:
```
[
    {
        "_id": "7afbe3e5c91220d395d51e63a9f32705",
        "text": "GlobalGiving: donate to charity projects around the world...",
        "themes": [
            { "name": "Animals", "id": "animals" },
            ...
        ],
        "url": "https://www.globalgiving.org",
        "country": "United States",
        "name": "GlobalGiving"
    },
    ...
]
```
`set_up_training_data` outputs (in addition to `fit` taking in) a file with format:
```
{
    "themes": {
        "Economic Development": 0,
        "Education": 1,
        ...
    },
    "targets": [
        [11, 6, 15, 12, 0, 1, 7, 2, 3, 8, 4, 10, 16],
        ...
    ],
    "urls": [
        "http://www.globalgiving.org",
        ...
    ],
    "text": [
        "globalgiving: donate to charity projects around the world...",
        ...
    ]
}
```
Each theme is given an index, and each array in targets corresponds with a url and string of text.  The numbers in the targets arrays correspond with the given theme indices.

### Functions
`get_words(text)`: Cleans raw text from websites.

`set_up_training_data(dataset, outfile_name)`: Prepares a dataset to be fit to the classifier.

`save_classifier(obj, filename)`: Saves the classifier.

`load_classifier(filename)`: Loads the classifier.

#### `NGO_SGDClassifier` Functions:

`__init__(self)`: Does nothing.

`fit(self, training_data)`: Fits the training data to the SGD model.

`predict(self, testing_data)`: Predicts what categories should be assigned to the testing data.

`get_f1_scores(self)`: Returns the mean f1 score over all predicted documents and a dictionary of category names to f1 scores.

`get_testing_targets(self)`: Returns the actual categories for each document to predict.

`get_target_map(self)`: Returns the mapping of theme names to indices.

## Application
GlobalGiving can leverage this classifier to be an indicator or the themes an NGO will likely have, based on the probability score and predicted labels returned by `predict`.  While the f1 scores at the moment may not indicate this classifier is excellent, this can still be used to see what an NGO generally does, or what it does with a high probability.  This classifier also has the advantage of being able to train and predict on an arbitrary set of labels - not just the current ones used by GlobalGiving.