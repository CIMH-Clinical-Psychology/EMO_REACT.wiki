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

### Decoding subjective emotional arousal from EEG during an immersive virtual reality experience
[`Hofmann, 2021`](https://doi.org/10.7554/eLife.64812)

