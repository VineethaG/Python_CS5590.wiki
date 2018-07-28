<html>
<h1 align="center">Python Lab Assignment-4</h1>
<pre>Team ID: 12
Team Member 1: Vineetha Gummadi, Class ID: 10
Team Member 2: Amulya Kasaraneni, Class ID: 14
</pre>
<h2>Objective:</h2> 
<ul>
<li>To implement the text classification using CNN model & RNN model and comparing the results.</li>
<li>To implement the image classification using CNN model.</li>
<li>To work with different datasets. </li>
</ul>

<h2>Task 1: Implementing text classification using CNN model:</h2>
<h3>Dataset: </h3>
<ul><li>Used polarity dataset with has  1000 positive and 1000 negative processed reviews on movies http://www.cs.cornell.edu/people/pabo/movie-review-data/ for both CNN & RNN for text classification.</li></ul>

<h3>Code Snippet:</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog1_train_rnn_code.png"></br>
<h3>CNN Model:</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog1_1.png">
<h3>Output</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog1_text_cnn_code2.png">
<h3>Accuracy & Loss values by tuning the hyper parameters:</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog1_text_cnn_output2.png">
<h3>tensor graph</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/text_CNN_tensor.png">


<h3>Task 2: Implementing text classification using RNN model:<h3>
<h3>Code Snippet:</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog2_train_rnn_code.png">
<h3>RNN Model</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog2_text_rnn_code.png">
<h3>Two stack LTSM:</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog2_text_rnn_code2.png">
<h3>Output</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog2_text_rnn_output.png>
<h3>Accuracy & Loss values by tuning the hyper parameters:</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog2_text_rnn_output2.png">
<h3>Tensor graph</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/Screenshot%20(18)%20(1).png">
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/Screenshot%20(11).png">
<h3>Task 3: Comparing the results of CNN & RNN models:</h3>
<ul><li>We used polarity dataset with has  1000 positive and 1000 negative processed reviews on movies http://www.cs.cornell.edu/people/pabo/movie-review-data/ for both the models for text classification
<li>We have tuned the hyperparameters to each model for text classification.</li>
<li>Tuned the hyperparameters for CNN model to get the good accuracy and less loss and achieved this for Adam optimizer with learning rate 0.01. i.e. Accuracy: 0.833333, Loss: 0.165703. </li>
<li>Also tuned the parameters for RNN model to get the good accuracy and less loss with Adam optimizer with learning rate 0.1 i.e. Accuracy= ”1”, loss=”0.085024”.</li>
<li>We observed that for RNN is accuracy is high compared to CNN model.</li>
<li>Which one is better depends on what the problem is. RNN is mostly useful for the problem to remember things, good for sequential data and predicting the future text. CNN is simple for text classification compared to RNN.</li>
</ul>
<h3>Task 4: Image Classification using CNN model:</h3>

<h4>Dataset: CIFAR 10 <h4>
<p>It consists of 60000 images and 10 classes i.e. 6000 images per class. There are 50000 train images and 10000 test images. Data set is divided into 5 training batches and 1 test batches each batch with 10000 images. </p> 

<h3>Code Snippet:</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog3_code.png">
<h3>Output</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Assignment%204_screenshots/prog4_1.png">
<h4>Hyperparameters:</h4>
<ul><li>Learning rate= 0.1</li>
<li>Adam optimizer</li>
<li>Epochs = 100</li>
<li>Dropout probability = 0.5</li></ul>

<h4>Approach: </h4>
<ul><li>CIFAR 10 dataset has 5 batches. We calculated loss and accuracy by considering single batch.</li>
<li>Each batch contains the labels and images of airplane, automobile, bird, cat, deer, dog, frog, horse, ship, truck.</li>
<li>Implemented the normalize function to take the image data and return the normalized Numpy array.</li>
<li>Implemented the one hot encoding for preprocessing.</li>
<li>Built the model: implemented the conv2d_maxpool function to apply the convolution, max pooling and then fully connected layer function.</li></ul>
<h4>Google Drive Link:</h4><a href="https://drive.google.com/open?id=1lad9vvAfQpWP-9gYXVoXbq0ddG9ke3ld">https://drive.google.com/open?id=1lad9vvAfQpWP-9gYXVoXbq0ddG9ke3ld<a>
<h4>Youtube Link:</h4><a href="https://www.youtube.com/watch?v=KU_cDNQn1K8">https://www.youtube.com/watch?v=KU_cDNQn1K8<a>


</html>