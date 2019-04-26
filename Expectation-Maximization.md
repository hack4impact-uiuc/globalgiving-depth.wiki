## Initial Aim
We attempted to use the Expectation Maximization algorithm for Gaussian Mixture Models to create unsupervised clusters. We wanted to see whether a clustering method would give us insight as to the similarity between organizations, potentially aiding in classifying organizations. 

## Approach
We used a dataset consisting of text scraped from non-profit organization websites. To clean the text, we first lowercased all text and kept only letters. Then, we removed stop words and stemmed them. Using this, we created a document term matrix consisting of frequencies of words for each document. We used spherical covariance matrices for the component gaussians. 

## Results
However, most organizations would be clustered into 1 of 3 clusters, while the remaining 10 or so clusters would be mostly empty. Additionally, we found that the clusters had little to no correlation to the given categorization of the organizations.

Below is a list of the clusters and the number of documents per category within each cluster.
```
Cluster 0: {'Education': 1, 'Health': 1, 'Human Rights': 1}
Cluster 1: {'Children': 6, 'Economic Development': 1, 'Education': 2, 'Democracy and Governance': 1, 'Women and Girls': 1}
Cluster 2: {'Animals': 1, 'Children': 1, 'Health': 1}
Cluster 3: {'Children': 2, 'Education': 2}
Cluster 4: {'Children': 14, 'Economic Development': 7, 'Education': 5, 'Health': 5, 'Women and Girls': 3, 'Animals': 2, 'Climate Change': 2, 'Environment': 2, 'Democracy and Governance': 1, 'Human Rights': 1, 'Technology': 1}
Cluster 5: {'Climate Change': 2, 'Children': 1, 'Economic Development': 1, 'Health': 1, 'Human Rights': 1}
Cluster 6: {'Climate Change': 1, 'Education': 1, 'Environment': 1}
Cluster 7: {'Climate Change': 2, 'Health': 2, 'Women and Girls': 2, 'Animals': 1, 'Children': 1}
Cluster 8: {'Children': 104, 'Education': 56, 'Economic Development': 55, 'Health': 30, 'Climate Change': 14, 'Human Rights': 13, 'Animals': 12, 'Disaster Recovery': 10, 'Environment': 10, 'Women and Girls': 10, 'Technology': 7, 'Democracy and Governance': 3, 'Microfinance': 1, 'Sport': 1}
Cluster 9: {'Children': 3, 'Economic Development': 1}
Cluster 10: {'Economic Development': 5, 'Children': 2, 'Climate Change': 2, 'Education': 2, 'Animals': 1, 'Health': 1}
Cluster 11: {'Children': 4, 'Education': 2, 'Disaster Recovery': 1, 'Economic Development': 1}
Cluster 12: {'Education': 2, 'Health': 2, 'Environment': 1}
Cluster 13: {'Children': 14, 'Education': 6, 'Health': 5, 'Economic Development': 3, 'Environment': 2, 'Climate Change': 1, 'Women and Girls': 1}
Cluster 14: {'Children': 8, 'Climate Change': 1, 'Economic Development': 1, 'Environment': 1}
```

We thought that this could be due to a disproportionate dataset - with some categories having higher frequencies than others. However, even when using a weighting corresponding to the proportion of each categorization in the dataset, this method had no results.

Our lack of results has a few potential causes:
1. our dataset was not very clean (the text scraped from websites still contained extraneous words)
2. many organizations were miscategorized (many had "Children" as the primary category)
3. there is no way to describe/numerically represent the similarity between documents using the current model

From this, we started exploring a [new categorization schema](https://github.com/hack4impact-uiuc/globalgiving-depth/wiki/Proposed-Recategorization-Scheme) and using numerical representations of documents like [document vectors](https://github.com/hack4impact-uiuc/globalgiving-depth/wiki/Document-Embeddings).