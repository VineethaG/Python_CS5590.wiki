<html>
<h1 align="center">Deep Learning ICP 7</h1>
<pre>
Team ID: 12
Class ID: 10, Vineetha Gummadi, 
Class ID: 14, Amulya Kasaraneni, 
</pre>
<h2>Objective:</h2> 
<ul>
<li>To work with different dataset</li>
<li>To compare One stack LSTM & Two stack LSTM.</li>
</ul>

<h2>Task 1: Dataset:</h2>
<h3>Code Snippet for loading new dataset:</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/dataset_code.png"></br>
<p><a ref="https://www.kaggle.com/nicapotato/womens-ecommerce-clothing-reviews>"We used the Womens Clothing E-commerce Clothing Reviews Dataset</a> </p>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/dataset.png"></br>
</br>
<p>Below are the observations for certain parameters</p>
<pre>Fashion dataset: Adam Optimizer
Layer 1 filter size: 32
Layer 2 filter size: 64
Final layer: 1028
test accuracy 0.9463
</pre>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/ot1.png">

<h2>Task 2: Comparing the accuracy for different parameters and different optimizers for MNIST & Fashion dataset.</h2>
<p>Below are the observations</p>
<pre>
Fashion dataset: Adam optimizer
Layer 1 filter size: 16
Layer 2 filter size: 36
Final layer: 128
test accuracy 0.8994
</pre>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/ot2.png">
<pre>
Fashion dataset: Gradient Descent optimizer
Layer 1 filter size: 32
Layer 2 filter size: 64
Final layer: 1028
test accuracy 0.4087
</pre>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/ot3.png">



<pre>Fashion dataset: Gradient Descent optimizer 
Layer 1 filter size: 16
Layer 2 filter size: 36
Final layer: 128
test accuracy 0.2079
</pre>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/ot4.png">

<pre>
MNIST dataset: Adam Optimizer
Layer 1 filter size: 32
Layer 2 filter size: 64
Final layer: 1028
test accuracy 0.9342
</pre>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/ot5.png">

<pre>
MNIST dataset: Adam optimizer
Layer 1 filter size: 16
Layer 2 filter size: 36
Final layer: 128
test accuracy 0.908
</pre>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/ot6.png">

<pre>MNIST dataset: Gradient Descent optimizer
Layer 1 filter size: 32
Layer 2 filter size: 64
Final layer: 1028
test accuracy 0.3755</pre>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/ot7.png">
 

<pre>MNIST dataset: Gradient Descent optimizer 
Layer 1 filter size: 16
Layer 2 filter size: 36
Final layer: 128
test accuracy 0.1146</pre>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/ot8.png">

<h3>Final Observations</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/fot.png">

<h3>Tensor Flow Gragh for Fashion dataset:</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/tensorflow.png">
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearningICP6/images/tensorflow1.png">

</html>
