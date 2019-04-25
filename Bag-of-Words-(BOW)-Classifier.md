## Summary
Bag of words is a statistical method of classifying documents based off the frequency and relevance of words in a document's text. In this implementation, bag of words is used to classify nonprofit organizations using their website's text.

Bag of words works in two steps:
1. Generate a dictionary of words with tf-idf scores for each category for the classifier to reference
2. Use the bag of words algorithm to classify organizations by counting/scoring the words contained in the website's text. The highest scored categories are the predicted classifications given to the organization

## What is TF-IDF?
Tf-idf is a weighting scheme that assigns each term in a document a weight based on its term frequency (tf) and inverse document frequency (idf). Tf-idf is especially valuable in the bag of words algorithm to increase the accuracy of its predictions by scoring words in an organization's text with a weighted score accounting for its relevance to each category, rather than simply summing the number of words that appear in each category.

* For example, the word "peacock" is more rare compared to the word "girl" across all categories. This rarity is accounted for by the "idf" in tf-idf scoring to make clear that it is a stronger indicator of a specific category, which in this case would be animals. 
* The word "peacock" would also be more common in websites with the theme "animal", rather than "economic development", accounted for by the "tf" in tf-idf scoring to indicate that multiple occurences of the same word in a given category will incline a prediction of that category.

## Why bag of words?
[occam's razor]

## Important note:
In this current implementation, bag of words predicts the 5 highest scored categories to give a broad understanding of the organizations mission, as well as the highest f1 score. This number is 100% arbitrary and can be changed. [more details]

## More details about functionality (maybe include references)
Input, output files

## File Structure
### Predictions.json
Format:
[
   [0,0,0,0,1,1,0,0,0,0,0,0,0,0,0,0,0,0],
   ...
]


### Training.json
Format:
The training data objects contain the following fields:

* "themes" : dictionary of possible theme classifications and it's corresponding index
* "targets" : list of lists of the correct themes for each organization by index
   * Example: if `targets[0][2] == 1`, then organization 0 has a positive predicted theme 2 (Education)
   * Example: if `targets[0][3] == 0`, then organization 0 has a negative predicted theme 3 ()
* "urls" : list of urls of each organization in global giving's database
* "text" : list of text scraped from the organization's website


### Dictionary.json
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


## Implementation details (how work? how use? what do? include links to a jupyter notebook example)
API documentation

## What can you do with this? (examples of how to leverage this on GG side)
## Conclusions and findings
```
 __________________________________________ 
| May your camel be as swift as the wind.  |
 ------------------------------------------ 
      \   ^__^
       \  (oo)\_______
          (__)\       )\/\
              ||----w |
              ||     ||
```

have picture somewhere