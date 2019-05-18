## Summary

Though visualization is not a functional component of our clustering and classifying algorithms, it is integral to interpreting the results which come of these processes. Visualizing word embeddings can be difficult to visualize as they often have hundreds of dimensions to account for; consequently, reducing the dimensionality of each vector to two dimensions allows it to be plotted on a simple cartesian plane. To do this, we use [principal component analysis](https://en.wikipedia.org/wiki/Principal_component_analysis).

### Process

1. Samples are generated. Keep track of the labels for each.
2. Normalize the variance, then perform PCA. A brief overview of what PCA does:
    1. Shift data by mean, center around zero
    2. Perform singular value decomposition to find eigenvalues of data
    3. Reconstruct the dataset using the number of requested singular values (in this case, two).
3. Plot each group of points. We draw from a list of 20 somewhat distinct colors to differentiate groups.
4. Plot the explained variance.

### Example

This example demonstrates the results of creating 100 dimensional document vectors from project summaries, reducing those vectors, then plotting them. The code which generates this figure can be found [here](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/clustering/centroid_analysis.ipynb).

![plot example](https://github.com/hack4impact-uiuc/globalgiving-depth/blob/master/images/plot.png)

As you might expect, the clusters (in this case, given by K-means) are best defined along the first principal component. A chart of the cumulative sums of the explained variance is included to track how much information is not represented on the plot. With most sets of word or document vectors, the first two dimensions account for at least half of the variance found within the data.