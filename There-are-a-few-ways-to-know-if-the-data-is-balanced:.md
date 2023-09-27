There are a few ways to know if the data is balanced:

* **Visual inspection:** You can visually inspect the distribution of classes in your dataset by plotting a bar chart or histogram. If one type is significantly larger than the other, then your dataset is likely imbalanced.
* **Classification report:** You can generate a classification report to see the precision, recall, and F1 score for each class. If the precision, recall, and F1 score are significantly different for each class, then your dataset is likely imbalanced.
* **Confusion matrix:** You can generate a confusion matrix to see how many examples of each class were correctly and incorrectly predicted. If the confusion matrix shows that the model is struggling to predict one class in particular, then your dataset is likely imbalanced.

If you find that your dataset is imbalanced, there are a number of things you can do to address the imbalance:

* **Oversampling:** Oversampling is a technique that increases the number of examples of the minority class. This can be done by duplicating examples of the minority class or by synthesizing new examples of the minority class.
* **Undersampling:** Undersampling is a technique that decreases the number of examples of the majority class. This can be done by randomly removing examples of the majority class or by using a more sophisticated technique such as Tomek links.
* **Weighted learning:** Weighted learning is a technique that assigns different weights to different examples based on their class. This can help to give the model more importance to the minority class.

Which technique you choose to use will depend on the specific dataset and the task that you are trying to accomplish. If you are unsure which technique to use, you can try out a few different techniques and see which one performs best on your data.

Here are some additional tips for handling imbalanced data:

* **Use a validation set:** A validation set is a set of data that is not used to train the model. The validation set is used to evaluate the performance of the model on data that it has not seen before. This can help you to identify any potential problems with overfitting and to tune the hyperparameters of the model.
* **Use cross-validation:** Cross-validation is a technique that splits the training data into multiple folds and trains the model on each fold. The model is then evaluated on the fold that it was not trained on. This can help you to get a more accurate estimate of the performance of the model and to identify any potential problems with overfitting.
* **Use a variety of metrics:** When evaluating the performance of the model, it is important to use a variety of metrics, such as precision, recall, and F1 score. This can help you to get a more complete picture of the performance of the model and to identify any potential problems with overfitting.

By following these tips, you can handle imbalanced data and improve the performance of your models.