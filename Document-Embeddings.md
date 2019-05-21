## Summary

We first used a pretrained word vector model to represent a document as the normalized sum of all of the word vectors inside of it. We visualized these and observed no clear patterns. We then augmented this model using document embeddings to try to capture more semantic meaning. Once these were generated, we clustered them using K-means. Upon inspecting the centroids of these clusters, we found document embeddings did indeed improve the effectiveness of our model.

## Word Embeddings
Our first implementation of document embeddings was with a naive implementation using word vectors. The python file is titled [WordVectors.py](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/processing/WordVectors.py) and some example implementation is in [document_vectors.ipynb](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/clustering/document_vectors.ipynb).

In the initialization of a WordVectors object, a file path `data_file` is provided. This file must have a list of objects with "summary" and 
"theme" text fields. This is loaded as the dataset. Then the word embedding model [en_core_web_lg](https://spacy.io/models/en#en_core_web_lg) is loaded from [spacy](https://spacy.io/).

The `get_word_vectors` method creates naive document vectors from the dataset. First, the text is processed using the `get_words` helper function which lowercases all the words and removes all non-letter characters. Additionally, it also removes stopwords using the `remove_stopwords` function from [gensim.parsing.preprocessing](https://radimrehurek.com/gensim/parsing/preprocessing.html). Then using the loaded word_embedding model, word vectors are created and summed to make naive document vectors. These are also normalized.

```python
 def get_word_vectors(self):
        """
        Creates naive document vectors by summing all word
        vectors for each document and normalizes them.
        Returns a list of naive document vectors.
        """
```

The `reduce_word_vectors` method uses PCA to reduce the matrix of document vectors generated to two dimensions for ease of visualization. The parameters are a list of word vectors and the number of components to reduce to (the default is 2). This outputs a feature matrix and explained variance for use in visualization.

```python
def reduce_word_vectors(self, vectors: list, pca_components=2):
        """
        Perform dimensionality reduction on feature matrix using PCA.
        Parameters:
            vectors: list of word vectors
            PCA_components: an integer (default 2) which is the number of
                principal components to use for PCA.
        Returns:
            X: reduced feature matrix, numpy.ndarray Nx2
            explained_variance: percentage increase in explained variance due
                to each principal component
        """
```

The `visualize` method uses Matplotlib to generate graphs. It takes one parameter: a list of vector labels. This is used in coloring the documents for plotting. Additionally, an explained variance vs. dimensions graph is plotted.

```python
def visualize(self, vector_labels: list):
        """
        Plots the reduced matrix of document embeddings using MatPlotLib.
        Plotted documents are colored according to given labels.
        Also plots a graph of explained variance vs. dimensions
        Parameters:
            vector_labels: list of labels for each document
        Returns:
            (fig, ax): the figure object and axis object which describes the
                figure. This is returned so it can be plotted or saved.
        """
```
## Document Embeddings
Our second, more comprehensive, implementation is using Gensim's Doc2Vec model. The python file is titled [DocumentEmbeddings.py](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/clustering/DocumentEmbeddings.py) and some example implementation is in [document_vectors.ipynb](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/clustering/document_vectors.ipynb) with analysis in [centroid_analysis.ipynb](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/clustering/centroid_analysis.ipynb).

### Doc2Vec
We used Gensim's Doc2Vec to create document vectors for each document in the dataset. Doc2Vec document vectors are numeric representations of the document of words.

In the initialization of a DocumentEmbeddings object, a file path `data_file` is provided. This is loaded as the dataset. This file must have a list of objects with a "summary" text field.

The `train` method creates Doc2Vec document vectors from the dataset. There are a few optional parameters that can be customized.
```python
def train(self, vector_size=100, window=10, min_count=500,
              workers=1000, dm=1, alpha=0.025, min_alpha=0.001,
              epochs=1, start_alpha=0.002, end_alpha=-0.016):
        """
        Train documents with Doc2Vec
        vector_size: int - size of document vectors generated
        window: int - maximum distance between the current and predicted
          word within a sentence
        min_count: int - ignores all words with total frequency lower than this
        workers: int - uses this many worker threads to train the model
        dm: {1,0} defines the training algorithm. If dm=1, uses 'distributed
          memory (PV-DM); otherwise uses 'distributed bag of words' (PV-DBOW)
        alpha: float - initial learning rate
        min_alpha: float - learning rate linearly drops to min_alpha
        epochs: int - number of iterations (epochs) over the corpus
        start_alpha: float - initial learning rate (replaces initial alpha
          in constructor)
        end_alpha: float - final learning rate; drops linearly from start_alpha.
          replaces min_alpha from constructor

        Return:
          model: Doc2Vec model
        """
```

### K-Means
K-Means clustering is an unsupervised algorithm that allows us to take a dataset and make inferences as to the similarities between documents.

In our specific implementation, we used project summaries, given to us by GlobalGiving, as documents in our K-Means clustering algorithm. From those clusters, we are then able to visualize what projects are most similar to each other. Additionally, we used K-Means in conjunction with document vectors (from Doc2Vec) where the project summaries are the documents.

The goals is to then label these clusters and use them as a basis to compare new projects or non-profit organizations that have yet to be classified.

Within the DocumentEmbeddings Class, there is a `cluster` method that takes in one argument, `n_clusters`, which specifies the number of K-Means clusters. This method will use the scikit-learn KMeans algorithm to create a KMeans model.

```python
def cluster(self, n_clusters=14):
        """
        Cluster document vectors using k-means
        n_clusters: int - number of clusters

        Return:
          kmeans_model: KMeans model
        """
``` 

Using the KMeans model, we can then get the centroids (center of each cluster). The `get_centroids` method returns these centroids.

```python
def get_centroids(self):
        """
        Get centroids (center of each cluster) from the KMeans model
        Return:
          centroids
        """
```

We can also print the top `n` words from each centroid using the `print_centroids` method.

```python
def print_centroids(self, topn):
        """
        Print top n words from each centroid from the KMeans model
        Prints (word, similarity (as a float))
        topn: int - top n words to print
        """
```

## Application

Given the findings that clustering document embeddings creates clusters of documents with similar semantic meanings, we can extend this method to draw topics from datasets themselves. By inspecting a dataset of nonprofit text, once this dataset is rendered into document vectors and clustered, the resulting clusters can represent some patterns within the group of organization, drawing natural categories.

Once clusters are either prescribed or attained algorithmically, we can attempt classification. Each cluster has a centroid, or a vector which represents the center of the cluster. Assuming that the distance from any given vector and a centroid indicates how closely that vector is related to that centroid's cluster, we can classify bodies of text by generating the document vector and comparing it to existing centroids.

## Conclusions and Findings

### Uncertainties

In the process of inspecting the clusters we obtained from the described method, we made the assumption that the centroid of a cluster can describe the documents which compose the cluster. We do not have a precise way to describe the variance within a cluster (given they can be overlapping or poorly formed), nor do we have a precise method to understand what the composition of a cluster implies about the relatedness of documents corresponding to vectors in the cluster.

Among the clusters found in the nonprofit summaries dataset ([one](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/clustering/centroid_analysis.ipynb), [two](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/clustering/document_vectors.ipynb)), there are usually several very well defined clusters such as an education group, a human rights group, and a disaster recovery group. There are also ambiguous clusters. At times these can be duplicates of other clusters, descriptions of seemingly random topics, or even find patterns we were not expecting such as a cluster described by words all relating to the business/administration aspects of a nonprofit.

Another source of uncertainty in this model is nonprofits which fall on the border between two clusters. How does this data point get described? Is it simply assigned to the nearest cluster? If it is truly ambiguous, is it part of both clusters, or neither? These questions remain unanswered for document vectors, along with what it means for a vector to be an outlier.

### Future Developments

Document embeddings show promise in finding relative descriptions for nonprofits. Future developments for these embeddings include building a classifier as well as training the embedding model on differing datasets.