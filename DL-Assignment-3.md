CS5590/490-Python/Deep Learning




DL- ASSIGNMENT-3













By: Syed Jawad Hussain Shah
Student ID: 16117985
Class ID: 46

 
Author: Syed Jawad Hussain Shah 
Introduction: 
                       Neural networks mostly worked based on two mechanisms, feed forward mechanism (for example CNN) and backpropagation mechanism (For example RNN and LSTM).  Convolutional neural network (CNN) is a one of the type of the deep learning artificial neural network suites that works on feed forward mechanism. Like other neural networks, CNN are inspired from biological process in neuron. Although CNN is widely use for image classification, its application also includes text classification. In CNN, traditional layers are replaced with convolutional layers and there is no memory to track what is learned in previous layers. Recurrent Neural Networks (RNN) works on backpropagation mechanism and contain one node. This node is fed with data, then it produces an output result and fed it back into itself. This cycle continues for model to learn. Long Short-Term Memory (LSTM) is a type of RNN model, which makes the model remember what is learned in the previous layer and use that knowledge to make better judgments in future. RNN’s are largely used for text processing and work better with time series data.
Objective: 
The objective of this lab task is to get familiar with text classification with neural networks and their implementation in python by using TensorFlow library. The features of this lab were to write three models, CNN, RNN, and LSTM and implement them on a single data file for text classification purposes in python using TensorFlow, NumPy, and other relevant python libraries. It was also desired to compare the three models with each other.  The graphs of these models were written in event files and were viewed in the TensorBoard by writing a command in the python terminal. The last part of the task was to measure the accuracy and loss of these models and compare the difference between these models based on the observations made. 
Approaches/Methods: 
               The approach used in this program is to implement three neural network models, CNN, RNN and LSTM, on the data for text classification purposes.  This dataset contained text reviews of the Areias do Seixo Eco-Resort, Portugal. The dataset contained 401 reviews that were collected between January and August of 2015. The reviews contained both positive and negative reviews for this hotel. This data was stored in the “Echo_hotel” text file and this same file was used as a data source for all the three models. The models were implemented to separate positive reviews from negative and count the number of each category (positive and negative). The models were initially trained and then predictions were made based on training and weight was set accordingly to improve the models accuracies. The optimizer used is gradient decent and the activation function for internal layer is sigmoid and relu,  and for output layer is SoftMax. 

Workflow: 
1)	Initially, libraries were imported for three models:
CNN:

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/CNN_libimport.JPG)

LSTM:

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/LSTM_libimport.JPG) 

RNN:
 

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/RNN_libimport.JPG) 

2)	Then, three models were defined:

CNN:

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/CNN_codemain.JPG)
![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/CNN_echo.JPG)
 
 
 



LSTM:
 
 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/LSTM_model1.JPG) 
 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/LSTM_model2.JPG)

RNN:

![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/RNN_model1.JPG)
![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/RNN_model2.JPG)
 

 



3)	After that, parameters were defined for three models


CNN:

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/CNN_Parameter.JPG)
 






LSTM:
 
![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/LSTM_Parameter.JPG)
 
RNN:
 
 ![]( https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/RNN_Parameter.JPG)



4)	In the last stages, model accuracy was calculated for Three models:

CNN:

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/CNN_accuracy.JPG)
 


LSTM:

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/LSTM_accuracy1.JPG)








RNN:
 
![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/RNN_Accuracy.JPG)
 
 
5)	Finally, score, and loss was calculated for 3 models:

CNN:

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/CNN_loss.JPG)
 
LSTM:

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/LSTM_loss.JPG)
 
RNN:

  ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/RNN_Loss.JPG)

	





Datasets: 
The data used is taken from C.Calheiros, S.Moro, P.Rita (ISCTE-IUL), https://archive.ics.uci.edu/ml/datasets/Eco-hotel. This dataset contained text reviews of the Areias do Seixo Eco-Resort, Portugal. The dataset contained 401 reviews that were collected between January and August of 2015. The reviews contained both positive and negative reviews for this hotel. This data was stored in the “Echo_hotel” text file and this same file was used as a data source for all the three models. The models were implemented to separate positive reviews from negative and count the number of each. 


Parameters:
The parameters used for three models are as follow:
CNN:
 
 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/CNN_Parameter.JPG)



RNN:
 

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/RNN_Parameter.JPG)


LSTM:

  ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/LSTM_Parameter.JPG)



 Evaluation and discussion:
            All the three models, CNN, RNN, and LSTM were implemented on text file(‘’Echo_text’’) for text classification purposes to categorize the 401 hotel reviews into two categories, positive and negative, and count the instances of each category.  The accuracies and loss functions of the models were measured. For the comparison purposes, the number of iterations (epochs) were kept constant for all the models, 15000. It was noticed that models give better accuracy with this number of iterations. Further same internal layer and output layer activation functions, sigmoid, relu and SoftMax, were used across all the three models.  The average accuracy of Convolutional neural network (CNN) was 93.93% and average loss was 17.93%. The average accuracy of Long Short-Term Memory (LSTM) was 85.56% and average loss was 38.25%. The average accuracy of Recurrent neural network (RNN) was 74.74% and average loss was 96.37%. 
 


Conclusion:
                    It turned out that out of all three neural network models (used for text classification in this assignment to categorize the 401 hotel reviews into two categories, positive and negative), Convolutional neural network (CNN) has the highest average accuracy (93.93%) and lowest average lost (17.93%). The second-best model was Long Short-Term Memory (LSTM) model with average accuracy of 85.56% and average loss of 38.25%. Recurrent neural network (RNN) model was the least accurate model among all of them with average accuracy of 74.74% and average loss of 96.37.25%. The results were as expected because CNN works with feed forward mechanism and the data set was good for such approach. The model higher accuracy shows that this approach is quite reliable and can be used to classify more of the similar data. However, when the number of turns (epochs) were lowered than 15000 to change the hyperparameters, the accuracy fell below than 90 %, which means that model performs better with more repetitions. The lower accuracy of RNN was also expected because RNNs work better with time series data in which samples are taken at periodically and values are stored. The hotel review data used for this assignment was not a time series data and for this reason the RNNs models showed lower accuracy and higher lost function values. The graphs of all the three models can be seen on TensorBoard. The screenshots of TensorBoard Graphs are pasted along with results below for all the three models:

Output and TensorBoard Screenshots for 3 models:
CNN:

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/CNN_OUTPUT.JPG) 
![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/CNN_Tensor.jpg)

 
LSTM:

 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/LSTM_accuracy.JPG)
![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/LSTM_tensor.PNG)
 






RNN:

![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/RNN_OUTPUT.JPG)
 ![](https://github.com/SyedJawadShah/CS5590Python-Spring2018/blob/master/DL-Assignment%203/Documentation/Image/RNN_Tensor.JPG.PNG)
 















References

https://opensource.com/article/17/11/intro-tensorflow
https://learningtensorflow.com/Visualisation/
https://github.com/cmasch/cnn-text-classification
https://archive.ics.uci.edu/ml/datasets/Eco-hotel
https://machinelearningmastery.com/sequence-classification-lstm-recurrent-neural-networks-python-keras/
https://github.com/pinae/LSTM-Classification/blob/master/train_lstm.py

