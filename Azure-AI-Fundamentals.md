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

## Deep Learning

Deep learning is an advanced form of machine learning that tries to emulate the way the human brain learns. The key to deep learning is the creation of an artificial neural network that simulates electrochemical activity in biological neurons by using mathematical functions

![image](https://github.com/user-attachments/assets/ce4c634b-b6b3-4bcb-91cf-892b94d88cda)

Just like other machine learning techniques discussed in this module, deep learning involves fitting training data to a function that can predict a label (y) based on the value of one or more features (x). The function (f(x)) is the outer layer of a nested function in which each layer of the neural network encapsulates functions that operate on x and the weight (w) values associated with them. The trained model includes the final weight values that result in the most accurate predictions. The weights in a neural network are central to how it calculates predicted values for labels. During the training process, the model learns the weights that will result in the most accurate predictions. 

## Transformers

AI applications are powered by language models, which are a specialized type of machine learning model that you can use to perform natural language processing (NLP) tasks, including:

* Determining sentiment or otherwise classifying natural language text.
* Summarizing text.
* Comparing multiple text sources for semantic similarity.
* Generating new natural language.

Today's cutting-edge large language models are based on the transformer architecture. Transformer models are trained with large volumes of text, enabling them to represent the semantic relationships between words and use those relationships to determine probable sequences of text that make sense. 

Transformer model architecture consists of two components, or blocks:

* An encoder block that creates semantic representations of the training vocabulary.
* A decoder block that generates new language sequences.

# Machine Learning Studio

# Azure AI Services

Azure AI Services (formerly known as Cognitive Services) provide pre-built AI models and APIs for integrating AI capabilities into applications without needing deep machine learning expertise.

Key Features:

**Vision:** Includes Computer Vision, Face API, and Custom Vision for image and video analysis.
**Speech:** Offers Speech-to-Text, Text-to-Speech, and Speech Translation services.
**Language:** Provides Text Analytics, Translator, and Language Understanding (LUIS) for natural language processing.
**Decision:** Includes Personalizer and Content Moderator for making intelligent decisions.
**Search:** Offers Bing Search APIs for web search capabilities

Sure, here's a Markdown table listing all the services available under Azure AI Services along with a brief description of each:

Markdown| Service       | Description                                                                 |
|---------------|-----------------------------------------------------------------------------|
| Computer Vision | Analyzes content in images and videos to extract information such as objects, text, and faces. |
| Face API        | Detects and recognizes human faces in images, providing attributes like age, emotion, and facial landmarks. |
| Custom Vision   | Allows you to build, deploy, and improve your own image classifiers.      |
| Form Recognizer | Extracts text, key/value pairs, and tables from documents to automate data processing. |
| Text Analytics  | Provides natural language processing features such as sentiment analysis, key phrase extraction, and language detection. |
| Translator      | Translates text in real-time across multiple languages.                   |
| Language Understanding (LUIS) | Enables developers to build natural language understanding into apps, bots, and IoT devices. |
| QnA Maker       | Creates a conversational question-and-answer layer over your data.        |
| Speech-to-Text  | Converts spoken language into text with high accuracy.                    |
| Text-to-Speech  | Converts text into natural-sounding speech.                               |
| Speech Translation | Translates spoken language in real-time.                               |
| Personalizer    | Provides a machine learning-based personalization service to deliver relevant content and experiences. |
| Content Moderator | Uses machine learning to detect potentially offensive or unwanted content in text, images, and videos. |
| Bing Search APIs | Provides search capabilities for web, images, videos, news, and more.    |
| Anomaly Detector | Detects anomalies in your time series data to identify potential issues. |
| Metrics Advisor | Monitors metrics and detects anomalies in real-time to help you maintain the health of your business. |

This table provides a concise overview of the various services available under Azure AI Services and their functionalities.


https://ml.azure.com/
