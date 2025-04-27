# Azure AI

## Responsible AI

Microsoft outlines six key principles for responsible AI: 

### accountability: 

* People should be held accountable for their actions and decisions
* Internal Review Bodies to provide guidance to AI systems
* ethical considerations into their development

### inclusiveness

* consider all human races and experiences.
* empower people with impairments.

### reliability and safety

* AI systems need to be reliable, safe, and resistant to manipulation.
* Rigorous testing, validation, monitoring, and model tracking processes are important.
* Utilizing a heatmap is a tool for ensuring reliability and safety in AI systems

### fairness

* AI systems should not discriminate based on gender, race, sexual orientation, or religion.
* Microsoft provides an AI fairness checklist and tools like Fairlearn for fairness assessment and improvement.


### transparency

* Transparency helps understand the data, algorithms, and transformation logic used in AI models.
* Azure Machine Learning provides snapshots for transparency and reproducibility.
* provides clarity regarding the purpose of AI solutions, the way they work, as well as their limitations.

### privacy and security.

* Personal data in AI systems should be protected and accessed without compromising privacy.
* Azure differential privacy helps preserve privacy by randomizing data and adding noise.
* Safeguards AI systems against cybersecurity threats.

| Aspect                   | Fairness                                           | Inclusiveness                                    |
|--------------------------|----------------------------------------------------|--------------------------------------------------|
| **Definition**           | Ensuring AI models do not favor or discriminate against any group | Ensuring AI models are accessible and usable by diverse groups |
| **Objective**            | To mitigate bias and ensure equitable treatment    | To accommodate diverse needs and perspectives    |
| **Focus**                | Bias detection and mitigation                      | Accessibility and usability for all users        |
| **Techniques**           | Bias detection tools, fairness metrics, and bias mitigation strategies | Inclusive design principles, accessibility features, and user feedback integration |
| **Evaluation**           | Analyzing model outputs for bias                   | Assessing user experience across diverse demographics |
| **Impact**               | Reducing discrimination and promoting equity       | Enhancing user experience and broadening AI applicability |
| **Examples**             | Ensuring equal accuracy across different demographic groups | Designing interfaces that are accessible to people with disabilities |
| **Tools**                | Fairlearn, Responsible AI dashboard                | Accessibility Insights, inclusive design guidelines |


# Machine Learning

The fundamental idea of machine learning is to use data from past observations to predict unknown outcomes or values. A machine learning model is a software application that encapsulates a function to calculate an output value based on one or more input values. The process of defining that function is known as _training_. After the function has been defined, you can use it to predict new values in a process called _inferencing_

![image](https://github.com/user-attachments/assets/210deef0-ee4f-4087-9ff1-788988db4800)

1. Training data consists of past observations. In most cases, the observations include the observed attributes or features of the thing being observed in mathematical terms [x1,x2,x3..], and the known value of the thing you want to train a model to predict (known as the label), the value Y. For e.g if we are building a model to predict whether a patient is likely to get diabetes, Xs may be age, gender, blood sugar etc, and y is is diabetic or not
2. An algorithm is applied to the data to try to determine a relationship between the features and the label
3. The result of the algorithm is a model that encapsulates the calculation derived by the algorithm as a function - let's call it f. In mathematical notation: y = f(x)
4. Now that the training phase is complete, the trained model can be used for inferencing. 

## Types of Machine Learning

![image](https://github.com/user-attachments/assets/291c0dd8-30d7-4d2d-851c-fd0094c1fc7f)

## Supervised

Like the example above supervised is the model is trained with past data/attributes (x1,x2,...) and label Y. So to train the data we must know the Y

Types of supervised

### Regression

Regression is a form of supervised machine learning in which the label predicted by the model is a numeric value. Like number of sales of a given item based on attributes like time of the year
   * Multiple linear regression models the relationship between several features and a single label. The features must be independent of each other, otherwise, the model's predictions will be misleading.
   * Linear regression uses a single feature.
   * Logistic regression is a type of classification model, which returns either a Boolean value or a categorical decision. 

### Regression evaluation metrics

* **Mean Absolute Error (MAE)** is a measure of prediction error in regression analysis. It represents the average absolute difference between observed and predicted values.  It doesn't matter if the prediction was over or under the actual value (so for example, -3 and +3 both indicate a variance of 3). the mean (average) of the absolute errors in a linear reghression (2, 3, 3, 1, 2, and 3) is 2.33.

* **Mean squared error (MSE)** The mean absolute error metric takes all discrepancies between predicted and actual labels into account equally. However, it may be more desirable to have a model that is consistently wrong by a small amount than one that makes fewer, but larger errors. One way to produce a metric that "amplifies" larger errors by squaring the individual errors and calculating the mean of the squared values. This metric is known as the mean squared error (MSE).

In our ice cream example, the mean of the squared absolute values (which are 4, 9, 9, 1, 4, and 9) is 6.

* **Root mean squared error (RMSE)** The mean squared error helps take the magnitude of errors into account, but because it squares the error values, the resulting metric no longer represents the quantity measured by the label. In other words, we can say that the MSE of our model is 6, but that doesn't measure its accuracy in terms of the number of ice creams that were mispredicted; 6 is just a numeric score that indicates the level of error in the validation predictions.

If we want to measure the error in terms of the number of ice creams, we need to calculate the square root of the MSE; which produces a metric called, unsurprisingly, Root Mean Squared Error. In this case √6, which is 2.45 (ice creams).

* **coefficient of determination** All of the metrics so far compare the discrepancy between the predicted and actual values in order to evaluate the model. However, in reality, there's some natural random variance in the daily sales of ice cream that the model takes into account. In a linear regression model, the training algorithm fits a straight line that minimizes the mean variance between the function and the known label values. The coefficient of determination (more commonly referred to as R2 or R-Squared) is a metric that measures the proportion of variance in the validation results that can be explained by the model, as opposed to some anomalous aspect of the validation data (for example, a day with a highly unusual number of ice creams sales because of a local festival).

### **Classification** : 

Again can be two types **Binary**  and **Multiclass**

### Binary Classification

The label determines whether the observed item is (or isn't) an instance of a specific class, two possible values. e.g diabetic or not. 

To train the binary classification model, we'll use an algorithm to fit the training data to a function that calculates the probability of the class label being true (in other words, that the patient has diabetes). Probability is measured as a value between 0.0 and 1.0, such that the total probability for all possible classes is 1.0. So for example, if the probability of a patient having diabetes is 0.7, then there's a corresponding probability of 0.3 that the patient isn't diabetic. There are many algorithms that can be used for binary classification, such as **_logistic regression_**, which derives a sigmoid (S-shaped) function with values between 0.0 and 1.0, like this:

![image](https://github.com/user-attachments/assets/8cd37dc8-05ba-4319-9cbe-157fb165b180)

### Binary classification evaluation metrics

* **Confusion Matrix** The first step in calculating evaluation metrics for a binary classification model is usually to create a matrix of the number of correct and incorrect predictions for each possible class label. this is called _confusion matrix_

![image](https://github.com/user-attachments/assets/6ee7ddd4-95da-4f60-a51f-82a996c7f6e5)

ŷ=0 and y=0: True negatives (TN)
ŷ=1 and y=0: False positives (FP)
ŷ=0 and y=1: False negatives (FN)
ŷ=1 and y=1: True positives (TP)

The arrangement of the confusion matrix is such that correct (true) predictions are shown in a diagonal line from top-left to bottom-right.

* **Accuracy** 

You can calculate from the confusion matrix is accuracy - the proportion of predictions that the model got right. Accuracy is calculated as:

**(TN+TP) ÷ (TN+FN+FP+TP)** In the case of our diabetes example, the calculation is: (2+3) ÷ (2+1+0+3) = 5 ÷ 6 = 0.83. So for our validation data, the diabetes classification model produced correct predictions 83% of the time.

* **Recall** 

is a metric that measures the proportion of positive cases that the model identified correctly, also known as _true positive rate (TPR)_. In other words, compared to the number of patients who have diabetes, how many did the model predict to have diabetes? The formula for recall is:

**TP ÷ (TP+FN)** For our diabetes example: 3 ÷ (3+1) = 3 ÷ 4 = 0.75

* **Precision** 

Precision is a similar metric to recall, but measures the proportion of predicted positive cases where the true label is actually positive. In other words, what proportion of the patients predicted by the model to have diabetes actually have diabetes?

**TP ÷ (TP+FP)** For our diabetes example: 3 ÷ (3+0) = 3 ÷ 3 = 1.0

* **Area Under Curve (AUC)**. It measures the ability of a model to distinguish between positive and negative classes by assessing the area under the Receiver Operating Characteristic (ROC) curve. In the scenario of predicting stock prices, you are dealing with a regression problem aiming to forecast continuous numerical values (e.g., stock prices).

### Multiclass Classification

A label that represents one of multiple possible classes. e.g Based on attributes like director, cast whether a movie is comedy, horror, etc. Multiclass classification algorithms are used to calculate probability values for multiple class labels, enabling a model to predict the most probable class for a given observation.

* **One-vs-Rest (OvR) algorithms** : One-vs-Rest algorithms train a binary classification function for each class, each calculating the probability that the observation is an example of the target class. Each function calculates the probability of the observation being a specific class compared to any other class. For our penguin species classification model, the algorithm would essentially create three binary classification functions:

**f0(x) = P(y=0 | x)**
**f1(x) = P(y=1 | x)**
**f2(x) = P(y=2 | x)**

* **Multinomial algorithms** : Creates a single function that returns a multi-valued output. The output is a vector (an array of values) that contains the probability distribution for all possible classes - with a probability score for each class which when totaled add up to 1.0:

**f(x) =[P(y=0|x), P(y=1|x), P(y=2|x)]**
 
### Evaluating a multiclass classification model

* **The confusion matrix** for a multiclass classifier is similar to that of a binary classifier, except that it shows the number of predictions for each combination of predicted (ŷ) and actual class labels (y):

![image](https://github.com/user-attachments/assets/2d5497e0-94c9-47c2-a7e0-a802b43e9f9d)

  
## UnSupervised

Unsupervised machine learning involves training models using data that consists only of feature values without any known labels. Only one kind which is Clustering

## Clustering

A clustering algorithm identifies similarities between observations based on their features, and groups them into discrete clusters. With Classification, you already know the classes to which the observations in the training data belong; so the algorithm works by determining the relationship between the features and the known classification label. In clustering, there's no previously known cluster label and the algorithm groups the data observations based purely on similarity of features.

### Evaluating a clustering model

There are multiple metrics that you can use to evaluate cluster separation, including:

* **Average distance to cluster center**: How close, on average, each point in the cluster is to the centroid of the cluster.
* **Average distance to other center**: How close, on average, each point in the cluster is to the centroid of all other clusters.
* **Maximum distance to cluster center**: The furthest distance between a point in the cluster and its centroid.
* **Silhouette**: A value between -1 and 1 that summarizes the ratio of distance between points in the same cluster and points in different clusters (The closer to 1, the better the cluster separation).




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

Useful links - [Transformers, explained: Understand the model behind ChatGPT] (https://www.youtube.com/watch?v=Pnd8bCJ4Z3A&t=8s) and [Transformers Explained | Simple Explanation of Transformers] (https://www.youtube.com/watch?v=ZhAz268Hdpw)

![image](https://github.com/user-attachments/assets/990217e2-3d55-44da-bcae-3beb25bb0e49)

### Word Embeddings

The first step in realizing transformer is embedding, i.e converting a word to a number. Google's word2vec is a tool/library which was a pioneer to address that. Any word like King or Queen is converted to a vector based on many parameters, the more the parameters the more accurate the vector is. A vector for a word like King can be represented as [002, 323, 993,0.0002.....] so on, similarly a word like majesty which is something similar will have similar vector. All words which an LLM model is trained on is represented in a multi dimensional vector space and words which are related are linked    , something like this

![image](https://github.com/user-attachments/assets/589c0e7c-bbf6-4403-8fe8-48b8cef24693)

An LLM like chatGPT has thousands of dimensions in a vector space to link each word in the universe. All this is called **static embedding**. The problem with static embedding is, it cannot provide context of the sentence, a word like _track _ may have different meaning, like railway track, music track, track a package. This is where **Contextual Embedding** is helpful, where the vector value for the word track is added to vector for music or railway to give context. Something like this

![image](https://github.com/user-attachments/assets/d5677fac-813a-46a9-9b1b-a66aa62f12a8)




Transformer model architecture consists of two components, or blocks:

* An encoder block that creates semantic representations of the training vocabulary.
* A decoder block that generates new language sequences.

# Azure Machine Learning

Azure Machine Learning is a cloud service for accelerating and managing the machine learning (ML) project lifecycle. 

# Azure AI Services (as of 04/2025)

Azure AI Services (formerly known as Cognitive Services) provide pre-built AI models and APIs for integrating AI capabilities into applications without needing deep machine learning expertise.

Key Features:

* **Vision:** Includes Computer Vision, Face API, and Custom Vision for image and video analysis.
* **Speech:** Offers Speech-to-Text, Text-to-Speech, and Speech Translation services.
* **Language:** Provides Text Analytics, Translator, and Language Understanding (LUIS) for natural language processing.
* **Decision:** Includes Personalizer and Content Moderator for making intelligent decisions.
* **Search:** Offers Bing Search APIs for web search capabilities

Just like any service in Azure, it has to be part of a resource. There are two types of AI service resources: multi-service or single-service. Your development requirements and how you want costs to be billed determine the types of resources you need.

* **Multi-service resource**: a resource created in the Azure portal that provides access to multiple Azure AI services with a single key and endpoint. Use the resource Azure AI services when you need several AI services or are exploring AI capabilities. When you use an Azure AI services resource, all your AI services are billed together.
* **Single-service resources**: a resource created in the Azure portal that provides access to a single Azure AI service, such as Speech, Vision, Language, etc. Each Azure AI service has a unique key and endpoint. These resources might be used when you only require one AI service or want to see cost information separately.



The current AI services are here

https://learn.microsoft.com/en-us/azure/ai-services/what-are-ai-services#available-azure-ai-services?azure-portal=true

## Azure AI Agent Service

[Azure AI Agent Service](https://techcommunity.microsoft.com/blog/azure-ai-services-blog/introducing-azure-ai-agent-service/4298357) is a fully managed service designed to empower developers to securely build, deploy, and scale high-quality, and extensible AI agents without needing to manage the underlying compute and storage resources. Within Azure AI Foundry, an AI Agent acts as a "smart" microservice that can be used to answer questions (RAG), perform actions, or completely automate workflows. 

## Azure AI model inference

provides access to the most powerful models available in the Azure AI model catalog. The models come from key model providers in the industry, including OpenAI, Microsoft, Meta, Mistral, Cohere, G42, and AI21 Labs. These models can be integrated with software solutions to deliver a wide range of tasks that include content generation, summarization, image understanding, semantic search, and code generation.

## Azure OpenAI Service

provides access to OpenAI's models including o-series, GPT-4o, GPT-4o mini, GPT-4, GPT-4 Turbo with Vision, GPT-3.5-Turbo, DALLE-3 and Embeddings model series with the security and enterprise capabilities of Azure.




## Azure AI Search 

Azure AI Search provides the infrastructure and tools to create search solutions that extract data from various structured, semi-structured, and non-structured documents. Formerly known as cognitive search is an enterprise-ready information retrieval system for your heterogeneous content that you ingest into a search index. Azure AI Search is the recommended retrieval system for building RAG-based applications on Azure, with native LLM integrations between Azure OpenAI Service and Azure Machine Learning. Azure AI Search results contain only your data, which can include text inferred or extracted from images, or new entities and key phrases detection through text analytics

Azure AI Search exists to complement existing technologies and provides a programmable search engine built on Apache Lucene

Azure AI Search comes with the following features:

* **Data from any source:** accepts data from any source provided in JSON format, with auto crawling support for selected data sources in Azure.
* **Multiple options for search and analysis:** including vector search, full text, and hybrid search.
* **AI enrichment:** has Azure AI capabilities built in for image and text analysis from raw content.
* **Linguistic analysis:** offers analysis for 56 languages to intelligently handle phonetic matching or language-specific linguistics. Natural language processors available in Azure AI Search are also used by Bing and Office.
* **Configurable user experience:** has options for query syntax including vector queries, text search, hybrid queries, fuzzy search, autocomplete, geo-search filtering based on proximity to a physical location, and more.
* **Azure scale, security, and integration:** at the data layer, machine learning layer, and with Azure AI services and Azure OpenAI.

![image](https://github.com/user-attachments/assets/ef81d2b8-6396-4460-9a5b-b5a2a15b3803)

A search index contains your searchable content. In an Azure AI Search solution, you create a search index by moving data through the following indexing pipeline:

1. **A data source**: the storage location of your original data artifacts, such as PDFs, video files, and images. For Azure AI Search, your data source could be files in Azure Storage, or text in a database such as Azure SQL Database or Azure Cosmos DB.
2. **Indexer**: automates the movement data from the data source through document cracking and enrichment to indexing. An indexer automates a portion of data ingestion and exports the original file type to JSON (in an action called JSON serialization).
3. **Document cracking**: the indexer opens files and extracts content.
4. **Enrichment**:  extract and enrich data to make it searchable. These AI skills can be either built-in skills, such as text translation or 
      Optical Character Recognition (OCR), or custom skills that you provide. Examples of AI enrichment include adding captions to a photo and 
      evaluating text sentiment
5. **Push to index**: the serialized JSON data populates the search index.
6. The result is a populated search index which can be explored through queries.


## Bot Service

 visual authoring tool for building Conversational AI applications

## Azure AI Content Safety

 an AI service that detects harmful user-generated and AI-generated content in applications and services. Azure AI Content Safety includes text and image APIs that allow you to detect material that is harmful. The interactive Content Safety Studio allows you to view, explore, and try out sample code for detecting harmful content across different modalities. The cloud-based  API provides developers with access to advanced algorithms for processing images and text and flagging content that is potentially offensive, risky, or otherwise undesirable.

## Azure AI Custom Vision

lets you build, deploy, and improve your own image classifiers. An image classifier is an AI service that applies content labels to images based on their visual characteristics. Custom Vision service requires you to provide your own labeled data to train the model. It does not provide pre-trained models for specific tasks. You need to provide images and labels that are specific to the problem you’re trying to solve. this only for static images

* Creating an object detection model in the Custom Vision service, one can indeed choose from a selection of predefined categories or domains. These predefined categories help guide the model to recognize specific types of objects within images, making the training process more efficient.

* Custom Vision service does allow to create object detection models specifically designed to identify and locate specific elements or objects within images. 
* Custom Vision service allows you to create object detection projects without choosing a domain

## Azure AI Document Intelligence
 
A cloud-based Azure AI service that uses machine-learning models to automate your data processing in applications and workflows. Document Intelligence is essential for enhancing data-driven strategies and enriching document search capabilities. Document Intelligence enables you to effectively manage the velocity at which data (wide variety of data types) is collected and processed and is key to improved operations, informed data-driven decisions, and enlightened innovation. There are pre built models on bank statement, check, contract , US Tax forms, etc. 

It is usually not used to identify entities like business owner from recipts, but only the items, $ amount etc

## Azure AI Vision

Azure service that uses Computer Vision that uses algorithms and techniques to extract meaningful information and insights from visual data, such as images and videos. Computer vision is used to analyze the video feed and detect e.g count the cars passing through the intersection. It describes the process of counting the number of cars passing through a traffic intersection using live camera feeds. The Azure AI Vision Image Analysis service can extract a wide variety of visual features from your images. For example, it can determine whether an image contains adult content, find specific brands or objects, or find human faces. 

One of the most common machine learning model architectures for computer vision is a convolutional neural network (CNN), a type of deep learning architecture. CNNs use filters to extract numeric feature maps from images and then feed the feature values into a deep learning model to generate a label prediction. This model at its basic is used for image classification

![image](https://github.com/user-attachments/assets/d4141102-122c-44fb-90d1-06756ac2483a)

object detection models combine CNN feature extraction layers with the identification of regions of interest in images to locate multiple classes of object in the same image. The latest innovation in image Ai processing is multi-modal models, which uses the concepts of transformers used in NLP and uses that for image processing,  in which the model is trained using a large volume of captioned images, with no fixed labels. An image encoder extracts features from images based on pixel values and combines them with text embeddings created by a language encoder. The overall model encapsulates relationships between natural language token embeddings and image features

![image](https://github.com/user-attachments/assets/c63fd451-2bfb-471e-8006-395bdf3c0a1d)

To use **Azure AI Vision**  , to only use vision and bill it seperately create a resource for Azure AI Vision, else create Azure AI services (custom vision comes under Azure AI services) when AI vision needs to be used with other services, with only one endpoint and key


Azure AI Vision supports multiple image analysis capabilities, including::

* **OCR** - Optical Character Recognition - service extracts text from images. You can use the Read API to extract printed and handwritten text from photos and documents.
* **Image Analysis** -  extracts many visual features from images, such as objects, faces, adult content, and auto-generated text descriptions.
    *  **The Caption** feature generates a one-sentence description for all image contents
    *  **Dense Captions** feature provides more detail by generating one-sentence descriptions of up to 10 regions of the image in addition to d 
       describing the whole image.  
    *  **Recognize Text** operation is used for extracting printed text from images.
    *  **Describe Image** operation can provide a human-readable description of the main subjects of the image, it returns a confidence score on the description
* **Object identification** generate bounding boxes identifying the locations of different types of objects in an image.  bounding box coordinates that indicate the top, left, width, and height of the object detected. You can use these coordinates to determine where in the image each object was detected, like this:
* **Image classification** involves assigning one or multiple labels or categories to an image based on its visual features. This will help in
       accurately identify objects, scenes, and activities present in the images, which can then be used as tags. 
* **Face Service** - provides AI algorithms that detect, recognize, and analyze human faces in images. Facial recognition software is important in many different scenarios, such as identification, touchless access control, and face blurring for privacy.
* **Video Analysis** -  includes video-related features like Video Retrieval. [Video Retrieval](https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/how-to/video-retrieval) lets you create an index of videos that you can search with natural language.
    * **video indexer** is incorrect because it is used for analyzing and indexing video content for easier retrieval or analysis to extract metadata, 
      such as detecting faces, objects, or speech within videos.
    * **Spatial Analysis** is the capability only analyzes the presence and movement of people on a video feed and produces events that other systems 
      can respond to
* **Semantic segmentation** is a computer vision technique that involves classifying every pixel in an image into a predefined category or class. Unlike other methods that detect objects or draw bounding boxes around them, semantic segmentation focuses on understanding the entire image at a pixel level, providing a detailed, pixel-wise map of the scene. Each pixel is assigned a label representing an object or area. This fine-grained classification helps in applications that require a comprehensive understanding of the visual environment, such as **medical imaging**, **satellite imaging, or autonomous systems**.

Here is the comparison between Custom Vision and Computer Vision Service in Azure
| Feature                  | Custom Vision                                      | Computer Vision Service                          |
|--------------------------|----------------------------------------------------|--------------------------------------------------|
| **Purpose**              | Creating, training, and deploying custom models    | Pre-trained models for general image analysis    |
| **Customization**        | Allows custom image classification and object detection models | Uses pre-built models                            |
| **Training**             | Users upload labeled images and train models       | No custom training required                      |
| **Capabilities**         | Custom image classification and object detection   | Image recognition, OCR, face detection, content moderation |
| **Use Cases**            | Specific needs like identifying custom products    | General image analysis, automated content moderation, extracting text from images |
| **User Control**         | Significant control over training and parameters   | Minimal setup, ready to use                      |
| **Deployment**           | Azure, on-premises, or edge devices via REST APIs  | Cloud service via REST APIs                      |
| **Ease of Use**          | Requires setup and training                        | Ready to use with minimal configuration          |


This table provides a clear and concise comparison of the two services, highlighting their main features and differences.



## Immersive Reader 

A tool that implements proven techniques to improve reading comprehension for emerging readers, language learners, and people with learning differences. You can use Immersive Reader in your web application by using the Immersive Reader SDK.

## Azure AI Language (Natural Language Processing)

A cloud-based service that provides Natural Language Processing (NLP) features for understanding and analyzing text. Use this service to help build intelligent applications using the web-based Language Studio, REST APIs, and client libraries. [Azure AI Foundry](https://ai.azure.com/) enables you to use most of the following service features without needing to write code.

Text analysis consists of the following steps in the order

###Tokenization 

The first step in analyzing a corpus is to break it down into tokens. For the sake of simplicity, you can think of each distinct word in the training text as a token, though in reality, tokens can be generated for partial words, or combinations of words and punctuation.

Tokenization involves the complex steps

* **Text normalization ** Before generating tokens, you may choose to normalize the text by removing punctuation and changing all words to lower case.
* **Stop word removal**. Stop words are words that should be excluded from the analysis. For example, "the", "a", or "it" make text easier for people to read but add little semantic meaning. 
* **n-grams** are multi-term phrases such as "I have" or "he walked". A single word phrase is a unigram, a two-word phrase is a bi-gram, a three-word phrase is a tri-gram, and so on. By considering words as groups, a machine learning model can make better sense of the text.
* **Stemming** is a technique in which algorithms are applied to consolidate words before counting them, so that words with the same root, like "power", "powered", and "powerful", are interpreted as being the same token.

### Frequency Analysis

After tokenizing the words, you can perform some analysis to count the number of occurrences of each token. The most commonly used words (other than stop words such as "a", "the", and so on) can often provide a clue as to the main subject of a text corpus. 

### Machine Learning for Text Classification

Another useful text analysis technique is to use a classification algorithm, such as logistic regression, to train a machine learning model that classifies text based on a known set of categorizations. A common application of this technique is to train a model that classifies text as positive or negative in order to perform sentiment analysis or opinion mining.
you can train a classification model using the tokenized text as features and the sentiment (0 or 1) a label. The model will encapsulate a relationship between tokens and sentiment - for example, reviews with tokens for words like "great", "tasty", or "fun" are more likely to return a sentiment of 1 (positive), while reviews with words like "terrible", "slow", and "substandard" are more likely to return 0 (negative).

### Embeddings 

It  is the encoding of language tokens as vectors, We can plot the location of tokens based on these vectors in three-dimensional space, like this

![image](https://github.com/user-attachments/assets/3218a073-23c7-48a8-9540-20caaa287aab)

Azure AI Language is a part of the Azure AI services offerings that can perform advanced natural language processing over unstructured text. Azure AI Language's text analysis features include:

* **Named entity recognition** identifies people, places, events, and more. This feature can also be customized to extract custom categories.
    * **Regular expression entities** are an effective tool in natural language processing (NLP) when you need to identify specific patterns in text. 
    Unlike machine learning models, which require large datasets and training, regular expressions allow for detecting predefined structures within 
    text, such as phone numbers, email addresses, credit card numbers, or flight numbers.
    * **Machine Learning Entity** requires a large set of training data to accurately identify patterns.
    * **pre built Entity** is designed to recognize common types of information such as dates, locations, and names. However, it is not primarily 
    intended for custom or specific patterns like flight numbers.
    * **list entity**  is used when you have a set of known items to extract, such as product names or specific locations. While list entities work 
    well for predefined values, they cannot handle the dynamic, pattern-based extraction required for flight numbers consisting of letters and digits.


* **Entity linking identifies** known entities together with a link to Wikipedia.
* **Personal identifying information** (PII) detection identifies personally sensitive information, including personal health information (PHI).
* **Language detection** identifies the language of the text and returns a language code such as "en" for English, language name as English. A score indicating a level of confidence in the language detection, 1.0 is highest. For a text with mixed language, The language detection service will focus on the predominant language in the text. The service uses an algorithm to determine the predominant language, such as length of phrases or total amount of text for the language compared to other languages in the text. There might be text that is ambiguous in nature, results in a value of unknown for the language name and the language identifier, and a score of **NaN** (which is used to indicate not a number).  
* **Sentiment analysis** and opinion mining identifies whether text is positive or negative. Azure AI Language uses a prebuilt machine learning classification model to evaluate the text. The service returns sentiment scores in three categories: positive, neutral, and negative. In each of the categories, a score between 0 and 1. For e.g a text has the confidence scores .04 positive, .36 neutral, and .60 negative, the sentiment is considered negative
* **Summarization** summarizes text by identifying the most important information.
* **Key phrase extraction** lists the main concepts from unstructured text. This is helpful when we need to extract the gist and the main subject of a text
* **Question Answering**. Question answering supports natural language AI workloads that require an automated conversational element. Typically, question answering is used to build bot applications that respond to customer queries. After provisioning a Language resource, you can use the Language Studio's custom question answering feature to create a project that consists of question-and-answer pairs. These questions and answers can be:

    * Generated from an existing FAQ document or web page.
    * Entered and edited manually.
    * Never from Images and Videos

In many cases, a project is created using a combination of all of these techniques; starting with a base dataset of questions and answers from an existing FAQ document and extending the knowledge base with additional manual entries. 

* **Conversational Language**

To work with conversational language understanding (CLU), you need to take into account three core concepts:

* **utterances** : An utterance is an example of something a user might say. something like "turn on the lights" 
* **entities**: the entity on which utterance is for, e.g lights on the command "turn on the lights"
* **intents**: the action , Turn ON  

_Authoring_ a model involves defining entities, intents, and utterances. Generating _predictions_ involves publishing a model so that client applications can take user input and return responses.

To use CLU capabilities in Azure, you need a resource in your Azure subscription. You can use the following types of resource:

* **Azure AI Language:** A resource that enables you to build apps with industry-leading natural language understanding capabilities without 
    machine learning expertise. You can use a language resource for authoring and prediction.
* **Azure AI services:** A general resource that includes CLU along with many other Azure AI services. You can only use this type of resource 
    for prediction.

The separation of resources is useful when you want to track resource utilization for Azure AI Language use separately from client applications using all Azure AI services applications.


## The Speech service 

Provides speech to text and text to speech capabilities. You can transcribe speech to text with high accuracy, produce natural-sounding text to speech voices, translate spoken audio, and use speaker recognition during conversations. AI speech capabilities enable us to manage home and auto systems with voice instructions

To accomplish this, the software typically uses multiple models, including:

* An acoustic model that converts the audio signal into phonemes (representations of specific sounds).
* A language model that maps phonemes to words, usually using a statistical algorithm that predicts the most probable sequence of words based on 
      the phonemes. The recognized words are typically converted to text

The model that is used by the **Speech to text API**, is based on the **Universal Language Model** that was trained by Microsoft. 
When you use the text to speech API, you can specify the voice to be used to vocalize the text. This capability offers you the flexibility to personalize you

To use Azure AI Speech in an application, you must create an appropriate resource in your Azure subscription. You can choose to create either of the following types of resource:

* A Speech resource - choose this resource type if you only plan to use Azure AI Speech, or if you want to manage access and billing for the 
      resource separately from other services.
* An Azure AI services resource - choose this resource type if you plan to use Azure AI Speech in combination with other Azure AI services, and 
      you want to manage access and billing for these services together.

Few other terms to be aware of

* **Sentiment Analysis** involves determining the emotional tone behind words to gain an understanding of the attitudes, opinions, and emotions of 
      a speaker.
* **Speech Recognition** involves transcribing spoken words into written text. While it can be a step in the process, speech recognition alone 
      does not translate text from one language to another.
* **Command Recognition** involves understanding and executing specific commands based on voice input
* **Speech Synthesis** is the process of artificial production of human speech, commonly used to enable a computer or device to read text aloud. It 
      does not involve translating from one language to another.

    

## Azure AI Translator 

A cloud-based neural machine translation service that can be used with any operating system. Translator powers many Microsoft products and services used by thousands of businesses worldwide for language translation and other language-related operations. Used for Text translation (not Speech), Document translation

Text translation can be used to translate documents from one language to another, translate email communications that come from foreign governments, and even provide the ability to translate web pages on the Internet. Many times you see a Translate option for posts on social media sites, or the Bing search engine can offer to translate entire web pages that are returned in search results.

Speech translation is used to translate between spoken languages, sometimes directly (speech-to-speech translation)(AVAILABLR IN AI SPEECH) and sometimes by translating to an intermediary text format (speech-to-text translation).

![image](https://github.com/user-attachments/assets/b70f6a20-f899-4969-bd44-f370617894d3)


https://ml.azure.com/

# Terms on ML Model and Azure Models

* **Receiver Operator Characteristic (ROC)** curve is simply a graph showing the performance of a classification model at all classification thresholds. The ROC curve is primarily used as a metric for other ML-related measurements such as AUC, which stands for “Area under the ROC Curve.
* **Feature engineering** is the process of transforming and creating new features from existing data to enhance the performance and predictive power of machine learning models. It is the process of transforming raw data into meaningful features that can improve the performance of machine learning models. It involves techniques such as creating new features, combining existing features, normalizing or scaling features, handling missing values, encoding categorical variables, and more. Feature engineering aims to extract relevant information from the data and create informative representations that enhance the predictive power of the model. Dividing a date into distinct month, day, and year elements is an example of Feature engineering.
* **Feature selection** is the process of selecting a subset of relevant features from the available set of features. Feature selection helps in choosing the most important features for the model.
* **Model evaluation** is the process is only of assessing the performance of a trained machine learning model using various metrics. Assessing the elements of a confusion matrix is an example of Model evaluation. 
* **Precision** is a measure of the number of true positive results divided by the sum of true positive and false positive results. not meant for regression use cases
* **Accuracy**  is typically used for classification tasks, not regression. It measures the proportion of correctly classified instances in a classification problem.






* **Confidence** is the context of classification problems, refers to the calculated probability of a classifier making a correct prediction. It is often measured on a scale from 0 to 100, indicates the degree of certainty or probability associated with a prediction. In classification problems, it represents the likelihood of accurately predicting an event. In natural language processing, higher confidence scores signify greater certainty in the provided answers, with answers ranked by descending confidence.
* **Cross-validation** is a common technique used for model evaluation, where the dataset is split into multiple subsets for training and validation to assess the model’s performance across different data samples
    * A validation set is used to assess the model’s performance on unseen data.  It helps in tuning the model’s hyperparameters and selecting the best model but is not used for the final assessment of the model.
    * A Validation set is not used to adjust the weights and biases of a model during training, that is the job of the training set
    * 
*  **Overfitting** occurs when a model becomes too complex and fits the training data too closely, resulting in poor generalization and reduced performance on unseen data.

# Azure Tools

## Azure Machine Learning

Azure Machine Learning provides advanced capabilities for managing and executing complex machine learning pipelines. The ability to use a graphical interface to define and orchestrate such pipelines is a task that benefits from the enhanced features and scalability offered by an _**enterprise **_workspace.Jupyter notebooks are commonly used for data analysis and exploration in machine learning. An enterprise workspace would provide the resources and capabilities needed for performing more comprehensive exploratory data analysis tasks.

Azure ML Studio can accomplish the following tasks:

* Prepare input data for the pipeline job
* Create three components to prepare the data, train and score
* Compose a Pipeline from the components
* Get access to workspace with compute
* Submit the pipeline job
* Review the output of the components and the trained neural network
* Register the component for further reuse and sharing within workspace

## Azure Machine Learning designer

Azure Machine Learning designer is a drag-and-drop UI interface for building machine learning pipelines in Azure Machine Learning Workspaces. It supports integration with cloud storage and includes modules for training deep neural networks. The building blocks of a pipeline are called assets in Azure Machine Learning, which includes:

* Data
* Model
* Component

Integration allows you to access and store data in cloud storage services, pre-built modules provide the necessary building blocks for designing and training complex deep-learning models.Azure ML Designer actually allows you to add a component that executes your custom Python or R code. Primary focus of this Azure ML designer is on building, testing, and deploying machine learning models using a visual canvas, and not for creating customized user interface. 

Here are some of the key categories and modules available:

**Data Input and Output**

* Import Data: Load data from various sources like Azure Blob Storage, Azure SQL Database, etc.
* Export Data: Save data to different destinations for further use or analysis.

**Data Transformation**

* Clean Missing Data: Handle missing values in your dataset.
* Filter Rows: Filter data based on specific conditions.
* Split Data  - Split Data component that you can use to divide a dataset into two distinct sets. You can also customize the way that data is divided. Some options support randomization of data. Others are tailored for a certain data type or model type.
* Add Rows -  is used to add new rows to a dataset.
* Select Columns in Dataset - this module is primarily used to select specific columns from a dataset only.
* Join Data - this module is used to combine or join two datasets. It’s not the module you need for creating a training dataset and a validation dataset.

**Data Preparation**

* Normalize Data: Scale data to a standard range.
* Partition and Sample: Split data into training and testing sets or create samples.
* Edit Metadata: Modify metadata attributes like data type or column names.

**Feature Engineering**

* Feature Selection: Identify and select the most relevant features.
* Feature Hashing: Convert categorical data into numerical format using hashing.

**Machine Learning Algorithms**

* Classification: Includes algorithms like Decision Forest, Boosted Decision Tree, and Logistic Regression.
* Regression: Algorithms such as Linear Regression, Decision Forest Regression, etc.
* Clustering: K-Means Clustering and other clustering techniques.

**Model Training**

* Train Model: Train a machine learning model using a selected algorithm.
* Tune Model Hyperparameters: Optimize model parameters for better performance.

**Model Evaluation**

* Evaluate Model: Assess the performance of trained models using metrics like accuracy, precision, recall, etc.
* Cross-Validate Model: Perform cross-validation to ensure model robustness.

**Model Scoring and Deployment**

* Score Model: Generate predictions using a trained model.
* Convert to Scoring Module: Prepare the model for deployment as a web service.

**Text Analytics**

* Extract N-Gram Features from Text: Process text data to extract n-gram features.
* Preprocess Text: Clean and prepare text data for analysis.

**Image Processing**

Convert to Image Directory: Prepare image data for processing.
Resize Image: Adjust image dimensions for analysis.

These modules allow users to build comprehensive machine learning pipelines without needing to write extensive code.



This service doesn’t exclusively focus on automatic algorithm selection. Users typically have the flexibility to choose the algorithm that best fits their problem and data

## AutoML

Automated machine learning, also referred to as automated ML or AutoML, is the process of automating the time-consuming, iterative tasks of machine learning model development. It allows data scientists, analysts, and developers to build ML models with high scale, efficiency, and productivity, all while sustaining model quality. The primary aim of AutoML is to automate various stages of the machine learning workflow, such as data preprocessing, feature engineering, model selection, hyperparameter tuning, and model evaluation. AutoML simplifies and accelerates the process of building high-performing machine learning models without requiring deep expertise in machine learning. **It only works for supervised learning models** and not meant for clustering

Provides an interactive canvas that allows users to visually connect datasets and modules, thereby facilitating the creation of machine learning workflows,  making the process of creating machine learning workflows more intuitive and efficient. Users can actually enable personalized processing steps by allowing users to incorporate custom Python scripts within training pipelines with Automated machine learning.

## Open AI Models

![image](https://github.com/user-attachments/assets/34df81bd-281c-4e78-9aed-3c84c8a43225)
