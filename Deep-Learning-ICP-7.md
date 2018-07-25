<html>
<h1 align="center">Deep Learning ICP 7</h1>
<pre>
Team ID: 12
Class ID: 10, Vineetha Gummadi, 
Class ID: 14, Amulya Kasaraneni. 
</pre>
<h2>Objective:</h2> 
<ul>
<li>To work with different dataset</li>
<li>To compare One stack LSTM & Two stack LSTM.</li>
</ul>

<h2>Task 1: Dataset:</h2>
<h3>Code Snippet for loading new dataset:</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/dataset_code.png"></br>
<a href="https://www.kaggle.com/nicapotato/womens-ecommerce-clothing-reviews">We used the Womens Clothing E-commerce Clothing Reviews Dataset</a></br>
<p>We used review dataset of csv format in which "Text Reviews" is in 5 column and stored the text in "data.txt" for each review.</p>
<h3>Dataset Format</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/dataset.png"></br>
</br>
<h3>Task 2:Comparing One stack LSTM & Two stack LSTM.</h3>
<h3>One Stack LSTM</h3>
<b> rnn_cell = rnn.BasicLSTMCell(n_hidden)</b>
<h3>Below are tensor, loss & accuracy graphs</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/l1_gragh1.png">
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/l1_gragh.png">
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/l1_gragh2.png">
<h3>TwoStack LSTM</h3>
<b> rnn_cell = rnn.MultiRNNCell([rnn.BasicLSTMCell(n_hidden),rnn.BasicLSTMCell(n_hidden)])</b>
<h3>Below are tensor, loss & accuracy graphs</h3>
<img src="">
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/l2_gragh.png">
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/l2_gragh2.png">
</html>
