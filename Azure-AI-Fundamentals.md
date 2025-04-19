# Machine Learning

The fundamental idea of machine learning is to use data from past observations to predict unknown outcomes or values. A machine learning model is a software application that encapsulates a function to calculate an output value based on one or more input values. The process of defining that function is known as _training_. After the function has been defined, you can use it to predict new values in a process called _inferencing_

![image](https://github.com/user-attachments/assets/210deef0-ee4f-4087-9ff1-788988db4800)

1. Training data consists of past observations. In most cases, the observations include the observed attributes or features of the thing being observed in mathematical terms [x1,x2,x3..], and the known value of the thing you want to train a model to predict (known as the label), the value Y. For e.g if we are building a model to predict whether a patient is likely to get diabetes, Xs may be age, gender, blood sugar etc, and y is is diabetic or not
2. An algorithm is applied to the data to try to determine a relationship between the features and the label
3. The result of the algorithm is a model that encapsulates the calculation derived by the algorithm as a function - let's call it f. In mathematical notation: y = f(x)
4. Now that the training phase is complete, the trained model can be used for inferencing. 

## Types of Machine Learning

![image](https://github.com/user-attachments/assets/291c0dd8-30d7-4d2d-851c-fd0094c1fc7f)

### Supervised

Like the example above supervised is the model is trained with past data/attributes (x1,x2,...) and label Y. So to train the data we must know the Y

Types of supervised

1. **Regression** : Regression is a form of supervised machine learning in which the label predicted by the model is a numeric value. Like number of sales of a given item based on attributes like time of the year
2. **Classification** : Again can be two types
    * **Binary**: The label determines whether the observed item is (or isn't) an instance of a specific class, two possible values. e.g diabetic or not. 
    * **Multiclass**:   a label that represents one of multiple possible classes. e.g Based on attributes like director, cast whether a movie is comedy, horror, etc 
  
### UnSupervised

Unsupervised machine learning involves training models using data that consists only of feature values without any known labels. Only one kind which is Clustering

1. **Clustering** :   A clustering algorithm identifies similarities between observations based on their features, and groups them into discrete clusters.With Classification, you already know the classes to which the observations in the training data belong; so the algorithm works by determining the relationship between the features and the known classification label. In clustering, there's no previously known cluster label and the algorithm groups the data observations based purely on similarity of features.


# Machine Learning Studio

# Azure AI Services

https://ml.azure.com/
