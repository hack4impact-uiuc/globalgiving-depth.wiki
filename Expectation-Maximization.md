## Initial Aim
We attempted to use the Expectation Maximization algorithm for Gaussian Mixture Models to create unsupervised clusters. We wanted to see whether a clustering method would give us insight as to the similarity between organizations, potentially aiding in classifying organizations. 

## Approach
We used a dataset consisting of text scraped from non-profit organization websites. To clean the text, we first lowercased all text and kept only letters. Then, we removed stop words and stemmed them. Using this, we created a document term matrix consisting of frequencies of words for each document. We used spherical covariance matrices for the component gaussians. 

## Results
However, most organizations would be clustered into 1 of 3 clusters, while the remaining 10 or so clusters would be mostly empty. Additionally, we found that the clusters had little to no correlation to the given categorization of the organizations.

Even when using a weighting corresponding to the proportion of each categorization in the dataset, this method had no results.