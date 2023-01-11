## Here are the short highlights of scientific journals that work on **emotion classification**, i.e., predicting valence or arousal level.
***

### Predicting Exact Valence and Arousal Values from EEG
[`Galvão, 2021`](https://doi.org/10.3390/s21103414)

Dataset: AMIGOS, DEAP, DREAMER

Experimental Scenario:
> In each dataset, participants were alone watching different videos to elicit their emotions while EEG signals were recorded using Emotiv EPOC. Participants rated their arousal, valence, and dominance values using Self-Assessment Manikin (SAM) in each dataset.

Experimental Evaluation:
> 1.  Evaluate the accuracy of the predicted values of valence and arousal
> 2.  Assess the classification accuracy using the predicted values

Prediction: Regression (instead of classifiers)
> * They tried to identify continuous valence and arousal values. 
> * **Results:** K-Nearest Neighbors (KNN) and Random Forest (RF) achieved good results (more than 0.755), with KNN showing the lowest error.

Classification: using the estimated valence and arousal values
> * Identifying 2 classes (low/high arousal, low/high valence) --> KNN-based model was the best result
> * Identifying 4 classes (quadrants) --> KNN-based model was the best result

REMARKS:
* Combining features, brain waves, and machine learning methods helped to build the best possible model to predict the exact valence and arousal values.
* Features extracted in Beta and Gamma frequencies were the most accurate
* Alpha band is useful for predicting valence
* Explore more about the combination between features and regressors/classifiers (since entropy features in combination with RF showed good results for analyzing ECG signals.)
***

### Emotion Classification Based on Biophysical Signals and Machine Learning Techniques

[`Bālan, 2019`](https://doi.org/10.3390/sym12010021)

Rating Dataset: DEAP database
> 40 valence/arousal/dominance ratings of 32 participants

Input: 

 > 1. 32 EEG channels (raw values/approximate entropy/Petrosian fractal dimension/Higuchi fractal dimension)
 > 2. Peripheral signals (hEOG, vEOG, zEMG, tEMG, GSR, respiration rate, PPG and temperature)

Main task: To classify whether there is emotion (1) or lack of emotion (0) 
> 6 emotions: Anger. Joy, Surprise, Disgust, Fear, Sadness

Classification methods:
> * Deep Neural Networks (DNN1 - DNN4): various number of hidden layers and neuron per layer
> * Classification model: SVM, Random Forest, LDA, KNN (scikit learn)
> * Dataset split: 70% training and 30% test
> * Trained and cross-validated 10 times
> * Feature selection: with and without
	* Without
	* Fisher score
	* Principal Component Analysis (PCA)
	* Sequential Forward Selection (SFS)

Results:
> Highest accuracy **without** feature selection:
> * Anger --> SVM (98.02%) using *Petrosian and Higuchi*
> * Joy --> KNN (87.9%) using *Petrosian*
> * Surprise --> KNN (85.01%) using *raw EEG*
> * Disgust --> KNN (95%) using *Petrosian*
> * Fear --> KNN (90.75%) using *raw EEG*
> * Sadness --> SVM (90.8%) using *Higuchi*

> Highest accuracy **with** feature selection:
> * Anger --> KNN + Fisher (97.52%) using *raw EEG*
> * Joy --> LDA + SFS (100%) using *raw EEG*
> * Surprise --> SVM + SFS (96%) using *raw EEG*
> * Disgust --> RF + Fisher (90.23%) using *Higuchi*
> * Fear --> KNN + Fisher (83.39%) using *Higuchi*
> * Sadness --> SVM + Fisher (86.43%) using *Higuchi*

Remarks: Deep learning models were not really significantly robust compared to SVM, KNN, LDA, etc. 
