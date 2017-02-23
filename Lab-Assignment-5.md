                                                # Lab Assignment 5

Solution 1:

Spark program for Machine Learning task to class images based on categories. Here we used Random forest tree method classification algorithm.

I took the hand written data set images of Digits 0,1 and 4 and letter A. Collected the train and test set data. Using Random Forest Tree classifier we calculate the accuracy and confusion matrix.

The purpose behind taking this data set is to evaluate how well this algorithm predicts the human written digits and letters. But the out come is disappointing, as the accuracy is not very high.

Below are the screen shots of them

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%205/Documentation/Screenshots/Confusion%26%20Accuracy.PNG)

The Digit 0 is predicted correctly as zero.

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%205/Documentation/Screenshots/Correct%20Predict.PNG)

Due to noise in the data set images, some times it does not predict correctly.

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%205/Documentation/Screenshots/Wrong%20predict.PNG)


Solution 2:

Created a client application using Spark API, to predict the images from data set.

Below are the screen shots:

Digit 1 is predicted correctly

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%205/Documentation/Screenshots/one.png)

Digit 0 is predicted

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%205/Documentation/Screenshots/Zero.png)

Whereas Digit 4 is predicted as zero

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%205/Documentation/Screenshots/four_error.png)



