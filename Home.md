### Mindmap links:

[Deep Learning](https://www.xmind.net/m/iksuaQ)

[MXNet](https://www.xmind.net/m/uvVGmd)

Activation functions animations:

[[https://vitalflux.com/wp-content/uploads/2020/10/activation_functions.gif]]

<img width="646" alt="image" src="https://user-images.githubusercontent.com/78783675/163865497-435a5255-46b6-4ea8-8b48-8979b0072475.png">

### How the activation function helps in the learning process:

<img width="796" alt="image" src="https://user-images.githubusercontent.com/78783675/163685042-ac710ece-e020-4bd4-a123-d4de7815e3aa.png">


## A visual proof that neural nets can compute any function:
[A visual proof that neural nets can compute any function](http://neuralnetworksanddeeplearning.com/chap4.html)


### Neural Network Zoo
[Neural Network Zoo](https://www.asimovinstitute.org/neural-network-zoo/)

![image](https://user-images.githubusercontent.com/78783675/163695450-1429e266-272a-4dc7-9412-3ac00c32a71b.png)





**Convolution:**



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




**Intel BigDL Library:**

`https://www.intel.com/content/www/us/en/developer/videos/introduction-to-bigdl-on-apache-spark-part2.html`

`https://media.nips.cc/Conferences/2016/Slides/6203-Slides.pdf`


**Using CNN and Fully Connected Network:**

![image](https://user-images.githubusercontent.com/78783675/164949744-0d335e45-e603-453a-b993-a47d4ecb43bb.png)

**Transfer Learning and Gluon Zoo:**

![image](https://user-images.githubusercontent.com/78783675/164950042-cbdf2135-a083-4115-9cf0-3046aab4650e.png)

Transfer Learning: 

We usually start with an existing pre-trained network, then we remove the last activation function (usually softmax) and treat the final pool later as a feature extractor. Then we connect the FC laters to the head of network. Then the new FC later is fined tuned.


![image](https://user-images.githubusercontent.com/78783675/170623741-397297eb-bfca-4742-b3cf-6f8fd848d59c.png)


[Gluon Zoo](https://cv.gluon.ai/model_zoo/index.html)

### A few useful links:

General Documentation
•	AWS AI Services https://aws.amazon.com/machine-learning/ai-services/ 
•	Machine Learning on AWS https://aws.amazon.com/machine-learning/ 
•	AWS Architecture Center -> Machine Learning https://aws.amazon.com/architecture/ 
•	Neural Networks https://en.wikipedia.org/wiki/Neural_network 
•	Pandas User Guide: https://pandas.pydata.org/pandas-docs/stable/user_guide/io.html
•	NumPy https://numpy.org/  [NumPy provides a high-performance multidimensional array and basic tools to compute with and manipulate these arrays.]
•	Scikit-Learn https://scikit-learn.org/stable/  [advanced mathematical library data, built on NumPy, SciPy, and Matplotlib libraries]
•	Matplotlib https://matplotlib.org/  [has almost every visualization, go-to solution]
•	Seaborn https://seaborn.pydata.org/  [subset of Matplotlib visualizations but nicer looking]
•	AWS Documentation https://docs.aws.amazon.com/ 
•	AWS Machine Learning Blog: https://aws.amazon.com/blogs/machine-learning/  
•	JupyterLab vs Jupyter https://jupyterlab.readthedocs.io/en/stable/getting_started/overview.html 
•	Amazon Elastic Inference https://docs.aws.amazon.com/sagemaker/latest/dg/ei.html 
•	Jupyter web site https://jupyter.org/  
•	Jupyter Notebook Documentation https://jupyter-notebook.readthedocs.io/en/stable/  
•	Jupyter Markdown https://jupyter-notebook.readthedocs.io/en/stable/examples/Notebook/Working%20With%20Markdown%20Cells.html 
Deep Learning Frameworks
•	MXNet https://aws.amazon.com/mxnet/ 
•	MXNet ND Array Tutorial https://github.com/dmlc/mxnet-notebooks/blob/89939c617191828b8172836341780ab7be8ceb7b/python/basic/ndarray.ipynb 
•	MXNet 1.7 Python API Documentation https://mxnet.apache.org/versions/1.7.0/api/python/docs/api/index.html 
•	TensorFlow https://www.tensorflow.org/ 
•	Caffe2 https://www.caffe2.ai/ 
•	Torch https://github.com/torch 
•	Keras https://keras.io/ 
•	Theano http://deeplearning.net/software/theano/ 
•	Caffe http://caffe.berkeleyvision.org/ 
•	Microsoft Cognitive Toolkit (CNTK) https://www.microsoft.com/en-us/cognitive-toolkit/ 
•	Gluon https://github.com/gluon-api/gluon-api/ 
•	Introducing Gluon: a new library for machine learning from AWS and Microsoft (2017) https://aws.amazon.com/blogs/aws/introducing-gluon-a-new-library-for-machine-learning-from-aws-and-microsoft/
Amazon SageMaker 
•	Amazon SageMaker Documentation https://docs.aws.amazon.com/sagemaker/latest/dg/whatis.html 
•	Amazon SageMaker Python SDK documentation https://sagemaker.readthedocs.io/en/stable/ 
•	SageMaker Pricing https://aws.amazon.com/sagemaker/pricing/ 
•	SageMaker Ground Truth https://docs.aws.amazon.com/sagemaker/latest/dg/sms.html  
•	Train a Model with Amazon SageMaker https://docs.aws.amazon.com/sagemaker/latest/dg/how-it-works-training.html 
•	Deploy a Model in Amazon SageMaker https://docs.aws.amazon.com/sagemaker/latest/dg/how-it-works-deployment.html 
•	Use Apache Spark with Amazon SageMaker https://docs.aws.amazon.com/sagemaker/latest/dg/apache-spark.html 
Instance Types and Compute Optimization
•	EC2 Instance Types -> Accelerated Computing https://aws.amazon.com/ec2/instance-types/ 
•	SageMaker Instance Types https://aws.amazon.com/sagemaker/pricing/instance-types/  
•	Amazon EC2 Inf1 Instances “High performance and the lowest cost machine learning inference in the cloud” https://aws.amazon.com/ec2/instance-types/inf1/ 
•	Amazon EC2 P3 Instances https://aws.amazon.com/ec2/instance-types/p3/ 
•	Amazon Elastic Inference https://aws.amazon.com/machine-learning/elastic-inference/ 
Data Sets 
•	CIFAR-10 dataset (Canadian Institute For Advanced Research) https://en.wikipedia.org/wiki/CIFAR-10 
•	CIFAR 10 and CIFAR 100 [https://www.cs.toronto.edu/%7Ekriz/cifar.html](https://www.cs.toronto.edu/~kriz/cifar.html) 
•	MNIST (Modified National Institute of Standards and Technology database)  https://en.wikipedia.org/wiki/MNIST_database 
•	MNIST data set (lab 1) http://yann.lecun.com/exdb/mnist/ 
Algorithms
•	Use Amazon SageMaker built-in algorithms https://docs.aws.amazon.com/sagemaker/latest/dg/algos.html 
•	Use Machine Learning Frameworks, Python, and R with Amazon SageMaker https://docs.aws.amazon.com/sagemaker/latest/dg/frameworks.html 
•	Use Your Own Algorithms or Models with Amazon SageMaker https://docs.aws.amazon.com/sagemaker/latest/dg/your-algorithms.html 
Network Architectures and Classes
•	Convolutional Neural Networks (CNNs / ConvNets) https://cs231n.github.io/convolutional-networks/  
•	Convolutional Neural Network https://en.wikipedia.org/wiki/Convolutional_neural_network 
•	Calculate Output Size in Convolution Layer -> 
o	For example: image of size 128X128X3 and 40 filters of size 5X5
o	You can use this formula [(W-K+2P) /S] + 1.
	W is the input size - in this case 128
	K is the Kernel size - in this case 5
	P is the padding, default of 0
	S is the stride – default of 1
o	Output Shape = (128-5+0)/1+1 => Output Shape = (124,124,40)
•	Long short-term memory (LSTM) -> https://en.wikipedia.org/wiki/Long_short-term_memory 
•	Residual Neural Network (ResNet) -> https://en.wikipedia.org/wiki/Residual_neural_network 

Activation Functions 
•	Activation Functions in Neural Networks https://towardsdatascience.com/activation-functions-neural-networks-1cbd9f8d91d6  
•	Activation Functions -> https://en.wikipedia.org/wiki/Activation_function 
•	Rectified Linear Unit (ReLU) https://en.wikipedia.org/wiki/Rectifier_(neural_networks) 
•	Softmax https://en.wikipedia.org/wiki/Softmax_function 

Loss Functions
•	Loss Functions (Part 1), Alexis Alulema, https://alexisalulema.com/2017/12/07/loss-functions-part-1/ 
•	Classification Loss Functions (Part II), Alexis Alulema, https://alexisalulema.com/2017/12/15/classification-loss-functions-part-ii/ 
•	Optimization: Loss Function Under the Hood (Part I), Shuyu Luo, https://towardsdatascience.com/optimization-of-supervised-learning-loss-function-under-the-hood-df1791391c82 
•	Loss Function (Part II): Logistic Regression, Shuyu Luo, https://towardsdatascience.com/optimization-loss-function-under-the-hood-part-ii-d20a239cde11 
Network Examples and Case Studies 
•	Zillow Provides Near-Real-Time Home-Value Estimates Using Amazon Kinesis https://d0.awsstatic.com/case-studies/PDF%20Case%20Studies/AWS-Casestudy_Zillow.pdf 
•	LeNet (1989) https://en.wikipedia.org/wiki/LeNet 
•	AlexNet (2012) https://en.wikipedia.org/wiki/AlexNet 
•	Review: ZFNet — Winner of ILSVRC 2013 (Image Classification) https://medium.com/coinmonks/paper-review-of-zfnet-the-winner-of-ilsvlc-2013-image-classification-d1a5a0c45103 
•	ZFNet https://paperswithcode.com/method/zfnet 
•	Deep Residual Learning for Image Recognition https://arxiv.org/abs/1512.03385 
Other Items
•	CUDA (an acronym for Compute Unified Device Architecture) “allows software developers and software engineers to use a CUDA-enabled graphics processing unit (GPU) for general purpose processing” https://en.wikipedia.org/wiki/CUDA  
•	Curse of Dimensionality https://en.wikipedia.org/wiki/Curse_of_dimensionality 
•	FLOPS (Floating Point Operations Per Second) -> https://en.wikipedia.org/wiki/FLOPS 
•	Tensor https://en.wikipedia.org/wiki/Tensor “In mathematics, a tensor is an algebraic object that describes a (multilinear) relationship between sets of algebraic objects related to a vector space. Objects that tensors may map between include vectors and scalars, and even other tensors.”
Deployment Example
•	MXNet package for AWS Lambda https://github.com/awslabs/mxnet-lambda 
Additional AWS Services 
•	Amazon API Gateway -> https://aws.amazon.com/api-gateway/  
•	AWS Batch https://aws.amazon.com/batch/  
•	AWS DeepLens https://aws.amazon.com/deeplens/ 
•	AWS IoT Greengrass https://aws.amazon.com/greengrass/ 
•	AWS IoT https://aws.amazon.com/iot/

Recommended Training and References 
•	The Machine Learning Pipeline on AWS https://www.aws.training/SessionSearch?pageNumber=1&courseId=38910 
•	Math for Machine Learning https://www.aws.training/Details/eLearning?id=26597   
•	Architecting on AWS https://www.aws.training/SessionSearch?pageNumber=1&courseId=10002  
•	Deep Learning on AWS https://www.aws.training/SessionSearch?pageNumber=1&courseId=13854 
•	AWS Certified Machine Learning - Specialty https://aws.amazon.com/certification/certified-machine-learning-specialty/ 
•	Deep Learning Book http://www.deeplearningbook.org/ 
•	Deep Learning on AWS https://aws.amazon.com/training/course-descriptions/deep-learning/ 
•	The Elements of Data Science (free e-Learning course) https://www.aws.training/Details/eLearning?id=26598 
•	Linear and Logistic Regression (free e-learning course) https://www.aws.training/Details/eLearning?id=26599 
•	Machine Learning Terminology and Process (free e-Learning course) https://www.aws.training/Details/eLearning?id=20294 
•	Dive into Deep Learning http://d2l.ai/ 
•	Data Science on AWS https://www.datascienceonaws.com/
•	Introduction to Containers https://kiku.aws.training/Details/eLearning?id=27182
