# Implementing Naïve Bayes method using scikit-learn library

Here, we are using the train_test_split function to split the data into training data and testing data as testing data = 20% and training data = 80%. 

Imported GaussianNB function to create the classifier.

Imported the given iris data set using a default read_csv() function in pandas.

**Using cross validation:**

Classifier is then trained by feeding it with training data.

Predict the class label by using Features of testing data.

**Evaluating the model on the testing part:**

This predicted value is then compared with known class label and evaluation parameters like accuracy, precision, recall are determined to calculate how the model works.

**Code:** 
![](https://github.com/sai-kolla/Python/blob/master/ICP4/Documentation/icp4_1%20code.png)

**output:**
![](https://github.com/sai-kolla/Python/blob/master/ICP4/Documentation/icp4_1%20output.png)

# Linear SVM

Here, we have created a linear SVM classifier using SVC (kernel = 'linear')

Classifier is then trained by feeding it with training data.

Predict the class label by using Features of testing data.

This predicted value is then compared with known class label and evaluation parameters like accuracy, precision, recall are determined to calculate how the model works.

**Linear SVM** has the **better accuracy** with 0.9666666666666667 than **Naive Bayes** classifier(0.9333333333333333) for this dataset.

**Code:**
![](https://github.com/sai-kolla/Python/blob/master/ICP4/Documentation/icp4_2%20code.png)

**Output:**
![](https://github.com/sai-kolla/Python/blob/master/ICP4/Documentation/icp4_2%20output.png)

# SVM with RBF(radial basis function) kernel

Data is divided into Training data(80%) and testing data(20%) using train_test_split().

Linear SVM Classifier is created by using SVC(kernel = 'rbf').

Classifier is then trained by feeding it with training data.

Predict the class label by using Features of testing data.

This predicted value is then compared with known class label and evaluation parameters like accuracy, precision, recall are 
determined to calculate how the model works.

**RBF kernel SVM** has the **better accuracy** with **1.0**

Code:
![](https://github.com/sai-kolla/Python/blob/master/ICP4/Documentation/icp4_3%20code.png)

Output:
![](https://github.com/sai-kolla/Python/blob/master/ICP4/Documentation/icp4_3%20output.png)







