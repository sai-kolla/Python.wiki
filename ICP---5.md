# correlation between Survived(target column) and Sex column in titanic Dataset.


**Code and Output Correlation score:**
![](https://github.com/sai-kolla/Python/blob/master/ICP5/Documentation/icp5_2%20code%20and%20output.png)

# K Means Clustering

**Code:**
![](https://github.com/sai-kolla/Python/blob/master/ICP5/Documentation/icp5_1%20code.png)


**Output**: Silhouette Score:
![](https://github.com/sai-kolla/Python/blob/master/ICP5/Documentation/icp5_1%20output.png)


**Clustering:**
![](https://github.com/sai-kolla/Python/blob/master/ICP5/Documentation/icp5_1%20clustering%20plot.png)

Filling the null values:

If the feature has more null values and it has no (or less) with our target class, then we can ignore that feature while training the model. This helps in building the model more efficiently and also in less time.

We can ignore the records with null values, while training the model. If more number of records have null values, then ignoring such records results in loss of data.

Replacing null values with mean, median, mode etc if the feature values are numeric.

If the feature values are categorical or mixed, then they can be imputed with the most frequent observations.

Using a Machine Learning model, Predicting the missing values can also be done.

In the given dataset Age is strongly correlated with the Target, so replacing the null values with mean is right approach.

**References:**

1.https://www.datacamp.com/community/tutorials/k-means-clustering-python