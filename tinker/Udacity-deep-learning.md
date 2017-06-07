# gochas for machine learning
- Lots of ML research are essentially finding the correct function to optimize.
- Rule of thumb: It needs >30 samples to change labels, to verify whether a change to the algorithm improved accuracy. Otherwise it could be noise.
- If sample set is small, the rate of accuracy needs to change a lot to prove the algorithm improved. So, we need _large_ dataset. But it is slow to train large dataset. Therefore, we need _SGD_ (stochastic gradient descent). It randomly choose a small sample to optimize towards gradient, each time walk a very small step. Finally it will end up with global optimal result.
- SDD is the core of DL, although it comes with a lot of issues in practice.
- It is important to make inputs mean as 0, and equal variance -- important for SGD. AND initialize inputs with random weights with small variance. (_Why?_) 
- Make SGD training steps smaller and smaller as it goes.
- There are many parameters to tune when doing SGD, e.g. initial learning rate, learning rate decay, momentum (How?), batch size, weight initialization.
- When things don't work, try lower learning rate first.
- _AdaGrad_ is a modified SGD, implicitly does initial learning rate, learning rate decay, and momentum. _Easier_ but not as good as fine tuned SGD.

# TensorFlow resources
+ Official tutorial: [official_guide][2]
+ Here is an example to use tensorflow: [tf_example_simple][1]
+ Tensorflow concepts
    - Variables: model parameters are variables, which are modified slightly at every step of SGD.
    - Placeholders: inputs are can be fed into placeholders, at each step.
    - _Model_ is a tensor, which describes how the output is calculated
    - _Loss_ is a tensor, which describes how to compute loss
    - Optimizer: An optimizer defines a set of operations to optimize the parameters, e.g. minimize loss at each step.
    - Here is official description of concepts, like tensor, variables, feeds, etc. [concepts][3]

# How to prevent overfitting
+ Early termination
+ Regularization: add a L2 regularization of the weight matrix to the loss function, to penalize large weights.
+ Dropouts: in a layer of deep model, randomly destroy half of the activations to 0 and double the remaining activations. This forces it to train a redundant model, which does not rely on any specific activation. An activation correspond to an input / a sample??


[1]: https://github.com/aymericdamien/TensorFlow-Examples/blob/master/examples/3_NeuralNetworks/multilayer_perceptron.py "tf_example_simple"
[2]: https://www.tensorflow.org/versions/r0.12/get_started/index.html "official_guide"
[3]: https://www.tensorflow.org/versions/r0.10/get_started/basic_usage.html "concepts"