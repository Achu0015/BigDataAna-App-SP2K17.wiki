                                                 # Lab Assignment 4


Image classification is done on set of data of Integers and letters. The digits 0, 1, 4 and letter A are trained using spark MLlib library.

I have collected a data set of images of '0', '1', '4' and 'A', all these images are trained and another data set of images for testing are used.

Using Decision Tree model algorithm we generate the histograms and confusion matrix for the data set, then finally the accuracy is measured on the scale of 0 to 1.

Below are the screen shots of procedure:

The screen shots of the Test Data are below:
![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Test_0.PNG)

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Test_1.PNG)

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Test_4.PNG)

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Test_A.PNG)

The screen shots of Train data are below:

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Train_0.PNG)

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Train_1.PNG)

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Train_4.PNG)

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Train_A.PNG)


Using the Spark MLlib library Decision Tree model was used here are the code snippets:

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/DMT.PNG)

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/DT_model.PNG)

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Decision%20Tree.PNG)

Once the spark program executed successfully, we generate the key descriptors, Histograms, Confusion Matrix and Accuracy score:

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Initial%20Run.PNG)

![](https://github.com/Achu0015/BigDataAna-App-SP2K17/blob/master/Lab%204/Documentation/Histogram.PNG)
