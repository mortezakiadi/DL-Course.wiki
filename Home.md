**Mindmap links:

[Deep Learning](https://www.xmind.net/m/iksuaQ)

[MXNet](https://www.xmind.net/m/uvVGmd)

**A simple Perceptron:**


<img width="646" alt="image" src="https://user-images.githubusercontent.com/78783675/163865497-435a5255-46b6-4ea8-8b48-8979b0072475.png">

**Artificial Neuron:

![image](https://user-images.githubusercontent.com/78783675/175081162-88391b79-c508-4803-93fb-4ac1eb81fff9.png)

**How the activation function helps in the learning process:**

<img width="796" alt="image" src="https://user-images.githubusercontent.com/78783675/163685042-ac710ece-e020-4bd4-a123-d4de7815e3aa.png">

**Activation Functions:**
![image](https://user-images.githubusercontent.com/78783675/163685106-6b00a23f-3959-451c-b13d-97dabec6e37c.png)

[A visual proof that neural nets can compute any function](http://neuralnetworksanddeeplearning.com/chap4.html)

**Feed-Forward:**

![image](https://user-images.githubusercontent.com/78783675/163693521-11d1150b-4008-4233-888f-b27f120d2157.png)

**Backpropagation:**
![image](https://user-images.githubusercontent.com/78783675/163693598-7a8febc0-f18a-4053-be35-5af6b3dd34b7.png)

[Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/)

![image](https://user-images.githubusercontent.com/78783675/163695450-1429e266-272a-4dc7-9412-3ac00c32a71b.png)

**NN Architecture:**

![image](https://user-images.githubusercontent.com/78783675/163695478-ef9d83f2-6777-4f89-abf1-998d9c1bf8be.png)



**Convolution:**
![image](https://user-images.githubusercontent.com/78783675/163694183-c47ac59d-f774-401b-8eec-5c87e70c1895.png)


The term **convolution** means applying some operation in one function by another function to fold it to a third function (f*g)
For example for Convolutional NN (CNN):
[Intuitively Understanding Convolutions for Deep Learning](https://towardsdatascience.com/intuitively-understanding-convolutions-for-deep-learning-1f6f42faee1)

And here is another visual animation about CNN: [Convolutional Neural Networks (CNNs / ConvNets)](https://cs231n.github.io/convolutional-networks/)

It seems our brain has specialized cells to detect the vertical line and horizontal line, see figure 3 in the following link:
[https://physoc.onlinelibrary.wiley.com/doi/pdf/10.1113/jphysiol.2009.170209](https://physoc.onlinelibrary.wiley.com/doi/pdf/10.1113/jphysiol.2009.170209)

<img width="796" alt="image" src="https://user-images.githubusercontent.com/78783675/163694015-b0cc2273-3c89-4b2c-8908-b9dc07f5a156.png">

[Loss Functions](https://alexisalulema.com/2017/12/07/loss-functions-part-1/)

**Cost function, learning rate and GD:**

A nice animation to show how cost function is related to **w** and **b** in linear regression is [here.](https://towardsdatascience.com/gradient-descent-animation-1-simple-linear-regression-e49315b24672)

Another source to show how **step size** (**learning rate**) and the shape of cost functions are important in finding the minimum [here.](https://fa.bianp.net/teaching/2018/eecs227at/gradient_descent.html)

Neural Network Right Here in Your [Browser](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=circle&regDataset=reg-plane&learningRate=1&regularizationRate=0&noise=0&networkShape=4,2&seed=0.37142&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false). Change the value of **learning rate** to see how that changes the way the NN learns.

**EFA vs. ENA:**

<img width="953" alt="image" src="https://user-images.githubusercontent.com/78783675/163695951-6f643ab9-8187-43da-a1a8-688376883379.png">

[AWS HPC Workshops](https://www.hpcworkshops.com/)

**Comparing GPUs, AWS Inferentia and Amazon Elastic Inference (EI):**
[AI accelerators](https://towardsdatascience.com/a-complete-guide-to-ai-accelerators-for-deep-learning-inference-gpus-aws-inferentia-and-amazon-7a5d6804ef1c)

<img width="619" alt="image" src="https://user-images.githubusercontent.com/78783675/169709204-19bed8f9-e114-411b-bfd4-e75f118b58c9.png">



**Synchronous and asynchronous training:**

![image](https://user-images.githubusercontent.com/78783675/163700525-1a486852-67fa-4ae3-b67f-18551e47288e.png)

**CUDA and GPU:**

![image](https://user-images.githubusercontent.com/78783675/163757312-55194d85-bdae-49cd-8a32-49856f6b8d6f.png)


**Intel BigDL Library:**

`https://www.intel.com/content/www/us/en/developer/videos/introduction-to-bigdl-on-apache-spark-part2.html`

`https://media.nips.cc/Conferences/2016/Slides/6203-Slides.pdf`


![image](https://user-images.githubusercontent.com/78783675/163857426-d06d0e50-c9c6-4deb-98cf-2db88d29917d.png)


**MXNet**

<img width="1267" alt="image" src="https://user-images.githubusercontent.com/78783675/164948228-97d2167f-b0cc-4f02-83a9-920b875262e0.png">



<img width="1102" alt="image" src="https://user-images.githubusercontent.com/78783675/164948249-b7a16bfa-006d-4806-8aba-2a4fe8875f30.png">


![image](https://user-images.githubusercontent.com/78783675/164948268-60c8e85e-f72b-4bf8-accd-8f81e60e8923.png)


**Using CNN and Fully Connected Network:**

![image](https://user-images.githubusercontent.com/78783675/164949744-0d335e45-e603-453a-b993-a47d4ecb43bb.png)

**Transfer Learning and Gluon Zoo:**

![image](https://user-images.githubusercontent.com/78783675/164950042-cbdf2135-a083-4115-9cf0-3046aab4650e.png)

Transfer Learning: 

We usually start with an existing pre-trained network, then we remove the last activation function (usually softmax) and treat the final pool later as a feature extractor. Then we connect the FC laters to the head of network. Then the new FC later is fined tuned.


![image](https://user-images.githubusercontent.com/78783675/170623741-397297eb-bfca-4742-b3cf-6f8fd848d59c.png)


[Gluon Zoo](https://cv.gluon.ai/model_zoo/index.html)

