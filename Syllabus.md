## Overview
This page contains a list of the readings for each week. Books will only be referred to as "Author Year"; the list of all books can be found in the bottom of the page.


## Literature by session

Week 1: *Introduction and deep learning for social scientists*
- No readings

<br>

Week 2 (February 10): *From logistic regression to neural networks*
  * *Preparation:*
    * Watch [3BLUE1BROWN's chapter 1](https://www.youtube.com/watch?v=aircAruvnKk) video on neural networks
    * Read [chapter 1](http://neuralnetworksanddeeplearning.com/chap1.html) of Michael Nielsen's book down to and including "A simple network to classify handwritten digits"

<br>

Week 3 (February 17): *Gradient descent, backpropagation, and cost functions*
  * *Preparation:*
    * Watch 3BLUE1BROWN’s chapter [2](https://www.youtube.com/watch?v=IHZwWFHWa-w&feature=youtu.be), [3](https://www.youtube.com/watch?v=Ilg3gGewQ5U&feature=youtu.be) and [4](https://www.youtube.com/watch?v=tIeHLnjs5U8&feature=youtu.be) videos on neural networks
    * Read the section [Learning with gradient descent](http://neuralnetworksanddeeplearning.com/chap1.html#learning_with_gradient_descent) in Chapter 1 in Nielsen's Book (the section "Implementing our network to classify digits" is optional for now)

<br>

Week 4 (February 24): *Overfitting, regularization & getting started with Keras*
  * *Preparation*
    * Watch Siraj's [motivational video](https://www.youtube.com/watch?v=j_pJmXJwMLA) on Keras
    * Check out the [Keras documentation](https://keras.io/). Read 'Home', 'Why use Keras', and 'Getting started -> Guide to Sequential model'
    * Read the section on [Overfitting and Regularization](http://neuralnetworksanddeeplearning.com/chap3.html#overfitting_and_regularization) in Chapter 2 of Nielsen's book (stop before 'Other techniques for regularization')
    * Read Chapter 3 [Why are deep neural networks hard to train](http://neuralnetworksanddeeplearning.com/chap5.html)? You can skip the two last sections.

<br>

Week 5 (March 2): *Architectures and concepts*
    * *Preparation*
        * Read Nielsen 2018, [Chapter 6](http://neuralnetworksanddeeplearning.com/chap6.html) on CNNs
        * Read Goodfellow 2016, [Chapter 10](http://www.deeplearningbook.org/contents/rnn.html) on RNNs
        * Watch Xander Steenbrugge, ["Variational Autoencoders"](https://www.youtube.com/watch?v=9zKuYvjFFS8&feature=youtu.be)
        * Watch Xander Steenbrugge, ["Learn how to morph faces with a Generative Adversarial Network!"](https://www.youtube.com/watch?v=dCKbRCUyop8&feature=youtu.be)
        * Read Jason Brownlee, ["A Gentle Introduction to Transfer Learning for Deep Learning"](https://machinelearningmastery.com/transfer-learning-for-deep-learning/)
        * Jason Brownlee, ["Transfer Learning in Keras with Computer Vision Models"](https://machinelearningmastery.com/how-to-use-transfer-learning-when-developing-convolutional-neural-network-models/)

<br>

Week 6 (March 9): *Text as Data 1*. [SR] -  fundamentals
  * *Preparation:* 
    * Install text processing packages with the following command: 
      * `conda install -c anaconda nltk`
      * `conda install -c conda-forge spacy`
      * `conda install -c anaconda gensim`

	*Brush-up reading*

	* building regular expressions: https://web.stanford.edu/~jurafsky/slp3/2.pdf
	* basic operations with strings, text files and webdata (especially chapter 3)
		* https://www.nltk.org/book/ch01.html
		* ** https://www.nltk.org/book/ch03.html **

	*Introductory texts*
	Pick one of the following texts.
		*"Machine Translation: Mining Text for Social Theory" by James A. Evans and Pedro Aceves: https://www.annualreviews.org/doi/pdf/10.1146/annurev-soc-081715-074206
		*"Text as Data" Matthew Gentzkow, Bryan T. Kelly and Matt Taddy: https://web.stanford.edu/~gentzkow/research/text-as-data.pdf
		*"Text as Data: The Promise and Pitfalls of Automatic Content Analysis Methods for Political Texts ": Justin Grimmer and Brandon M. Stewart. https://web.stanford.edu/~jgrimmer/tad2.pdf

<br>

Week 7 (March. 16): *Text as Data 2*. [SR] -  Datadriven discovery and measurement

This week we shall discuss how to do good and reliable measurement in text. We will situate this discussion in relation to the many off-the-shelf methods for data mining: and in particular rulebased and lexical approaches and topic modelling. Keywords are *measurement, prototyping, informations extraction, text clustering*
		
**Readings**
- Blei 2012: "Probabilitic Topic Models"
- Nelson 2017: "Computational Grounded Theory: A Methodological Framework"
- (re)read Grimmer and Stewart 2013: "Text as Data: The Promise and Pitfalls of Automatic Content Analysis Methods for Political Texts"

**Inspirational**
- Large-Scale Computerized Text Analysis in Political Science: Opportunities and Challenges
- Gerlach, Peixoto and Altmann 2018: "A network approach to topic models"
- Egami et al 2018 preprint: How to Make Causal Inferences Using Texts

<br>

Week 9 (March. 23): *Text as Data 3*. [SR] -  Transfer Learning for Text Classification
This session we shall discuss using NLP and supervised learning as measurement devices. We will cover recent progress in NLP using Transfer Learning. 

**Readings**:
- Sarkar, Dipanjan, Raghav Bali, and Tamoghna Ghosh. Hands-On Transfer Learning with Python. Chapter 4-5 and 7.
- Wang and MAnning 2012: ["Baselines and Bigrams: Simple, Good Sentiment and Topic Classification"](https://www.aclweb.org/anthology/P12-2018)
- Felbo et al. 2017: ["Using millions of emoji occurrences to learn any-domain representationsfor detecting sentiment, emotion and sarcasm"](https://arxiv.org/pdf/1708.00524.pdf)--- Deepmoji

State-of-the-art language modelling

- Devlin et al. 2018: ["BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding"](https://arxiv.org/abs/1810.04805) 
- Peters et al. 2017 ["Deep contextualized word representations"](https://arxiv.org/abs/1802.05365) -- ELMO
- Howard and Ruder 2018: ["Universal Language Model Fine-tuning for Text Classification"](https://arxiv.org/pdf/1801.06146.pdf)


* Week 10 (March. 30): *Text as Data 4*. [SR] - Bias in Meaurement. 
Finally we shall discuss how to use Classifiers as measurement devices. Understanding differential bias accross e.g. social groups, gender and ethnicity. And methods for bias correction.

Articles on Bias
- Kiritchenko and Mohammed 2018: ["Examining Gender and Race Bias in Two Hundred Sentiment Analysis Systems"](https://arxiv.org/pdf/1805.04508.pdf)
- On the issue in the NLP community: Bender and Friedman: ["Data Statements for Natural Language Processing:Toward Mitigating System Bias and Enabling Better Science"](https://openreview.net/pdf?id=By4oPeX9f)
- Bolukbasi et al. 2016: "[Man is to woman as computer programmer is to homemaker]"(https://arxiv.org/abs/1607.06520)
- Manzini et al. 2019: ["Black is to Criminal as Caucasian is to Police: Detecting and Removing Multiclass Bias in Word Embeddings"](https://arxiv.org/abs/1904.04047)
- Johansen, Hovy and Søgaard 2015: ["Cross-lingual syntactic variation over age and gender"](https://www.aclweb.org/anthology/K15-1011)
- Hovy and Søgaard 2015: ["Tagging performance correlates with author age"](https://www.aclweb.org/anthology/P15-2079)



## Books
- Nielsen, Michael. *Neural Networks and Deep Learning*, 2018. Web book available free [here](http://neuralnetworksanddeeplearning.com/)
- Goodfellow, Ian, and Bengio, Yoshua, and Courville, Aaron. "Deep Learning". MIT Press, 2016. Web book available free [here](https://www.deeplearningbook.org/).
- Jurafsky, Dan, and James H. Martin. *Speech and language processing*. Vol. 3. London: Pearson, 2014.
- Krippendorff, Klaus. Content analysis: An introduction to its methodology. Sage publications, 2018.
- Sarkar, Dipanjan, Raghav Bali, and Tamoghna Ghosh. Hands-On Transfer Learning with Python: Implement advanced deep learning and neural network models using TensorFlow and Keras. Packt Publishing Ltd, 2018.