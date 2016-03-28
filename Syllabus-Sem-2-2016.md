#Basic Module: 

## Wk1    Mar 25    Introduction: Applications and Models

**Speaker: Zhe Zhao, PhD Student, 1152543959@qq.com**

This seminar session provides a brief introduction to Deep Learning, including the core concepts, a brief history, and some applications demonstrating the success of DL as well as the famous DL models. Note that this session will not introduce technical details. Instead, it will give an overview of DL and explains why DL is so famous nowadays. The detailed content of this session is as follows. 

* Deep Learning in a Nutshell: Core concepts of DL
    + Reading list: [1], [2]
* A Brief History of Deep Learning
    + Reading list: [3]
* Applications and Well-Known Models
    + Image/Video Classification: Feed-forward model (CNN [4], [5])
    + Speech Recognition: Energy model (DNN-DBN [6])
    + NLP: Recurrence Neural Networks (RNN, GRU, LSTM [7], [8])

**Download:** [Slides] (https://github.com/JunChenRUC/Deep-Learning-Seminar/blob/master/introduction_to_deeplearning.ppt)

## Wk2	Apr 1   	Preliminaries: Linear/Logistic Regression

**Speaker: BoFang Li, PhD Student libofangfang@163.com**

This seminar session introduces Linear/Logistic Regression (LR) as preliminaries of Deep Learning due to three reasons:
 
1. LR is one of the most classic models in machine learning (ML), and LR is widely used in many applications for its simplicity, robustness and surprisingly effectiveness. LR reveals the principle and core concepts of ML. 
1. LR is the fundamental component of Neural Networks (NNs) and can also be viewed as the one-layer neural network. Therefore, LR is a very good candidate as a warm-up for the participants in the DL seminar. 
1. The training framework of the LR has four components, namely feed forward, loss function, back propagation, and weight tuning. The framework is commonly used in the remaining sophisticated models. 

Reading list: Chapters 1, 2, 3 in [9], [17]
  
## Wk3	Apr 15   	Multiple Layers Perceptron (MLP) and Training Framework

**Speaker: ChuanJie Lin, jaybeatlin1028@163.com**

This seminar session introduces Multiple Layers Perceptron (MLP), which is the most fundamental model in Neural Networks (NNs). 
* Feed forward: Full connection plus activate function
* Network structure: Multiple network layers
This session also presents the training framework of NNs and uses MLP training as a running example. Other NN models follow the same training framework as MLP, even though they may look different apparently. Specifically, the training framework includes:
* Loss function: Training criteria and objectives
* Back propagation: Partial derivatives with respect to loss, chain rule, etc.
* Weight tuning: learning rate, etc. 

Reading list: [10], [11], [12], [13]

## Wk4	Apr 22		Convolutional Neural networks (CNN)

**Speaker: ChuanJie Lin, jaybeatlin1028@163.com**
		
This seminar session introduces Convolutional Neural Networks (CNN), which can be viewed as a special MLP with local and shared weights. In particular, the network structure of CNN is different from MLP due to the convolutional and pooling layers. Correspondingly, the key difference in the training process of CNN is the way of computing derivatives in these two layers.
* Why CNN works
* What is CNN: Convolutional and pooling layers
* How to train CNN: Training process: computation of derivatives in convolutional and pooling layers
* Where CNN is useful: Applications: image/video classification, NLP

Reading list: [14], [15], [16]

## Wk5	May 6		Recurrent Neural Networks (RNN)

**Speaker: BoFang Li, PhD Student libofangfang@163.com**

This session introduces Recurrent Neural Networks (RNN), which has achieved great success in sequence processing, such as natural language processing (NLP).
* Why RNN works
* What is RNN: 
    + RNN abstraction architectures: Acceptor, encoder, transducer, encoder-decoder, stacked RNN, Bi-RNN, etc. 
    + RNN internal structures: Simple RNN, LSTM, GRU, etc. 
* Where RNN is useful: handling sequence data

Note that different RNN abstraction architectures and RNN internal structures can be combined to become complete models.

Reading list: [21-28]

## Wk6	May 13		Advanced Topics in Neural Network Training

**Speaker: TBD**

This seminar session introduces advanced topics in NNs and the training process. These topics are introduced MLP and CNN, because that they are quite difficult for the participants to understand in the beginning of the seminar. 
* Statistical Gradient Descent (SGD): Minibatch, fullbatch, etc. 
* Regularization: Droupout, denoising, weight decay, early stopping, etc.
* Pre-training: Autoencoder and RBM
* Activate function: sigmoid, tanh, relu, etc. 
* Loss function: Softmax, etc.

Reading list: [18], [19], [20]

# Advanced Module: 
## Wk7	TBD		Workshop on Apache SINGA	Wei Wang (SINGA Team)
This seminar session is of the advanced module for source code review. Only the students that choose the advanced module need to participate in this session. In this session, we will invite core developer of Apache SINGA to give a workshop, including
* Designing principles and performance of Apache SINGA
* Environment Setup
* Step-by-Step guidance of using Apache SINGA

## Wk8	Jun 3   	Code Review: MLP and Training (Advanced Module)
This seminar session is of the advanced module for source code review. Only the students that choose the advanced module need to participate in this session. 
* Install Apache SINGA: http://singa.apache.org/docs/installation_source.html
* Write Job Configuration of MLP: http://singa.apache.org/docs/quick-start.html
* Launch single-node training of MLP using SINGA
* Launch distributed training of MLD using SINGA

# Optional Sessions:
## Wk9	Jun 17 	Code Review: CNN (Advanced Module)		
This seminar session reviews the source code of CNN and its application in image classification in Apache SINGA.
* CNN training: Example “cifar10” in SINGA
* Source code of CNN: Implementation of convolutional and pooling layers

## Wk10	Jun 24 	Code Review: RNN (Advanced Module)
This seminar session reviews the source code of NN and its application in natural language processing in Apache SINGA.
* RNN training: Example “char-rnn” in SINGA
* Source code of RNN: Implementation of GRU layer

# References
1. http://www.kdnuggets.com/2015/01/deep-learning-explanation-what-how-why.html
1. https://devblogs.nvidia.com/parallelforall/deep-learning-nutshell-core-concepts/
1. https://devblogs.nvidia.com/parallelforall/deep-learning-nutshell-history-training/
1. Alex Krizhevsky, Ilya Sutskever, Geoffrey E. Hinton: ImageNet Classification with Deep Convolutional Neural Networks. NIPS 2012:1106-1114
1. Karen Simonyan, Andrew Zisserman: Two-Stream Convolutional Networks for Action Recognition in Videos. NIPS 2014:568-576
1. Abdel-rahman Mohamed, George E. Dahl, Geoffrey E. Hinton: Acoustic Modeling Using Deep Belief Networks. IEEE Trans. Audio, Speech & Language Processing (TASLP) 20(1):14-22 (2012)
1. Tomas Mikolov, Martin Karafiát, Lukás Burget, Jan Cernocký, Sanjeev Khudanpur: Recurrent neural network based language model. INTERSPEECH 2010:1045-1048
1. Junyoung Chung, Çaglar Gülçehre, KyungHyun Cho, Yoshua Bengio: Empirical Evaluation of Gated Recurrent Neural Networks on Sequence Modeling. CoRR abs/1412.3555 (2014)
1. http://openclassroom.stanford.edu/MainFolder/CoursePage.php?course=MachineLearning
1. http://www.iro.umontreal.ca/~pift6266/H10/notes/mlp.html
1. http://deeplearning.net/tutorial/mlp.html#mlp
1. http://deeplearning.stanford.edu/wiki/index.php/Backpropagation_Algorithm
1. http://vision.stanford.edu/teaching/cs231n/slides/winter1516_lecture4.pdf
1. http://deeplearning.net/tutorial/lenet.html
1. http://vision.stanford.edu/teaching/cs231n/slides/winter1516_lecture7.pdf
1. http://www.wildml.com/2015/11/understanding-convolutional-neural-networks-for-nlp/
1. http://deeplearning.net/tutorial/logreg.html
1. http://cs231n.github.io/optimization-1/
1. http://www.iro.umontreal.ca/~pift6266/H10/notes/gradient.html
1. http://cs231n.github.io/neural-networks-3/
1. http://vision.stanford.edu/teaching/cs231n/slides/winter1516_lecture10.pdf
1. http://www.wildml.com/2015/09/recurrent-neural-networks-tutorial-part-1-introduction-to-rnns/
1. http://www.wildml.com/2015/09/recurrent-neural-networks-tutorial-part-2-implementing-a-language-model-rnn-with-python-numpy-and-theano/
1. http://www.wildml.com/2015/10/recurrent-neural-networks-tutorial-part-3-backpropagation-through-time-and-vanishing-gradients/
1. http://www.wildml.com/2015/10/recurrent-neural-network-tutorial-part-4-implementing-a-grulstm-rnn-with-python-and-theano/
1. http://deeplearning.net/tutorial/rnnslu.html
1. http://deeplearning.net/tutorial/lstm.html
1. http://karpathy.github.io/2015/05/21/rnn-effectiveness/