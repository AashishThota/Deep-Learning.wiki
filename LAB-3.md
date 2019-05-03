**Team Details:**

**Name:** Aashish Thota

**Class Id:** 37

**Name:** Nikhil Sanka

**Class Id:** 34

**Name:** Sumanth Sanakkayala

**Class Id:** 33


**Task 1:** 

**Aim:** Build a Sequential model using keras to implement Linear Regression

**Approach:**

* Normalized the data i.e normalized all the features in the dataset
* Then built the basic neural network
* Use keras Wrapper class i.e Kerasregression to apply linear regression and find the error and loss of the model.

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc1.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc1g.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc1o.PNG?raw=true)

After changing the hyper parameters

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc1b.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc1bg.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc1bo.PNG?raw=true)



**Task 2:** 

**Aim :** Implement Logistic Regression on a Kaggle Dataset

**Approach**:  

* Normalized the data i.e normalized all the features in the dataset
* Built the neural model using softmax activation function
* plotted the loss for the model

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc2i.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc2ii.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc2o.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc2g.PNG?raw=true)

After Changing the hyper parameters

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc2bi.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc2bii.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc2bo.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc2bog.PNG?raw=true)

**Task 3:** 

**Aim:** Implement the image classification with CNN model on Kaggle Dataset

**Approach :** 

* Generated the image dataset from the images using ImageGenerator
* ImageGenerator produces iterator object of combined training features and labels
* Applied CNN with SGD optimizer 
* fitted the model on the training data

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc3.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/cnn.PNG?raw=true)

**Task 4:** 

**Aim**: Implement the text classification with CNN model on movie reviews dataset 

**Approach**: 

* Did word Embedding for the phrases 
* Then built LSTM neural network
* fitted the data onto the model
* plotted the loss

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc4.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc5o.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc5g.PNG?raw=true)

**Task 5**:

**Aim** : Implement the text classification with LSTM model on movie reviews dataset

**Appraoch**: 

* Did word Embedding for the phrases 
* Then built CNN 1D neural network
* fitted the data onto the model
* plotted the loss

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc5.PNG?raw=true)

![](https://github.com/AashishThota/Deep-Learning/blob/master/Lab3/documentation/pc4o.PNG?raw=true)

**Task 6**: 

Compare the results of CNN and LSTM models, for the text classification and describe, which model is best for the text classification based onyour results. Tune the hyperparameters to attain good accuracy and show the results.

As above outputs are showing that CNN has 55% accuracy where as LSTM has 63% accuracy on same dataset for the epochs size 5.Hence LSTM has right hand compared to CNN slightly but not major change .

**Video Link:** 
[Videos for lab 3](https://drive.google.com/drive/folders/1czrzeUnm9goOW5r76sna8RyCdXjJNOOX?usp=sharing)

**Reference :**
[Keras Models](https://keras.io/scikit-learn-api/)