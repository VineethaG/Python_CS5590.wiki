<html>
<h1 align="center">Deep Learning ICP 7</h1>
<pre>
Team ID: 12
Class ID: 10, Vineetha Gummadi, 
Class ID: 14, Amulya Kasaraneni. 
</pre>
<h2>Objective:</h2> 
<ul>
<li><h4>To work with different dataset</h4></li>
<li><h4>To compare One stack LSTM & Two stack LSTM.<h4></li>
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
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/l1_gragh.png">
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/l1_gragh2.png">
<h3>TwoStack LSTM</h3>
<b> rnn_cell = rnn.MultiRNNCell([rnn.BasicLSTMCell(n_hidden),rnn.BasicLSTMCell(n_hidden)])</b>
<h3>Below are tensor, loss & accuracy graphs</h3>
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/l1_gragh1.png">
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/l2_gragh.png">
<img src="https://github.com/VineethaG/Python_CS5590/blob/master/Deep%20Learning/DeepLearning_Lesson7/DeepLearning_Lesson7/sc/l2_gragh2.png">
<h4>Parameters</h4>
<pre>Dataset: Women’s Clothing E-commerce Reviews:
learning_rate = 0.01
training_iters = 10000
display_step = 1000
n_input = 5
# number of units in RNN cell
n_hidden = 512</pre>
<h3>One Stack LTSM:</h3>
<pre>One Stack LTSM:
Iter= 9000, Average Loss= 1.872751, Average Accuracy= 67.70%
['and', 'several', 'somewhat', 'cheap', '(net)'] - [over] vs [over]
Iter= 10000, Average Loss= 2.263454, Average Accuracy= 68.40%
['it', 'online', 'bc', "it's", 'petite.'] - [i] vs [i]
Optimization Finished!
Elapsed time:  4.769242986043294 min
Run on command line.
5 words: i happened to find it
i happened to find it in a store, and i'm glad i did a find it in and store, and i'm glad i did a find it in and store, and i'm glad i did a find
</pre>
<h3>Two Stack LTSM:</h3>
<pre>
 Two Stack LTSM:
Iter= 9000, Average Loss= 0.929461, Average Accuracy= 81.80%
['wanted', 'it', 'to', 'work', 'for'] - [me.] vs [me.]
Iter= 10000, Average Loss= 1.103702, Average Accuracy= 78.60%
['which', 'was', 'just', 'ok.', 'overall,'] - [the] vs [a]
Optimization Finished!
Elapsed time:  10.7495547970136 min
Run on command line.
5 words: i happened to find it
i happened to find it up! - but comfortable in to dress that the top half had comfortable directly the zipper half had comfortable directly the zipper half had comfortable directly 
</pre>
<h3>Observation:</h3>
<h4>We observed that accuracy is more with two stack. With two stack accuracy is 78.60% whereas with one stack is 68.40%</h4>
</html>
