# Machine Learning Specialization (Coursera)

My notebooks from the [Machine Learning Specialization](https://www.coursera.org/specializations/machine-learning-introduction) by DeepLearning.AI and Stanford Online, taught by Andrew Ng. It's three courses covering supervised learning, neural networks, decision trees, unsupervised learning, recommender systems and reinforcement learning, implemented in Python with NumPy, scikit-learn and TensorFlow.

<p>
<img src="images/regularized-logistic-regression.png" height="230" alt="Regularized logistic regression decision boundary">
<img src="images/kmeans-image-compression.png" height="230" alt="Image compressed to 16 colors with K-means">
</p>

*Left: a non-linear decision boundary from regularized logistic regression (82% training accuracy). Right: an image compressed to 16 colors with K-means.*

## Practice labs

The main programming assignments, implemented in NumPy and TensorFlow:

| Course | Practice lab | What I implemented |
|---|---|---|
| 1 | [Linear regression](course-1-supervised-learning/week-2/C1_W2_Linear_Regression.ipynb) | Cost function and gradient descent from scratch, to predict restaurant profits from city population |
| 1 | [Logistic regression](course-1-supervised-learning/week-3/C1_W3_Logistic_Regression.ipynb) | Sigmoid, cost, gradient descent and regularization, for university admissions (92% training accuracy) and microchip quality checks |
| 2 | [Neural networks for digit recognition](course-2-advanced-learning-algorithms/week-1/C2_W1_Assignment.ipynb) | A neural network in TensorFlow and in NumPy (vectorized forward pass) to recognize handwritten digits |
| 2 | [Multiclass digit classification](course-2-advanced-learning-algorithms/week-2/C2_W2_Assignment.ipynb) | Softmax and a multiclass network for digits 0–9 |
| 2 | [Applying ML advice](course-2-advanced-learning-algorithms/week-3/C2_W3_Assignment.ipynb) | Train/validation/test splits, diagnosing bias and variance, and regularization |
| 2 | [Decision trees](course-2-advanced-learning-algorithms/week-4/C2_W4_Decision_Tree_with_Markdown.ipynb) | Entropy, information gain and recursive tree building, to classify mushrooms as edible or poisonous |
| 3 | [K-means](course-3-unsupervised-learning-recommenders-rl/week-1/C3_W1_KMeans_Assignment.ipynb) | Centroid assignment and updates, applied to image compression |
| 3 | [Anomaly detection](course-3-unsupervised-learning-recommenders-rl/week-1/C3_W1_Anomaly_Detection.ipynb) | Gaussian density estimation and threshold selection, to detect failing servers |
| 3 | [Collaborative filtering](course-3-unsupervised-learning-recommenders-rl/week-2/C3_W2_Collaborative_RecSys_Assignment.ipynb) | A collaborative filtering cost function, to build a movie recommender |
| 3 | [Content-based filtering](course-3-unsupervised-learning-recommenders-rl/week-2/C3_W2_RecSysNN_Assignment.ipynb) | A neural network with separate user and movie networks, for content-based movie recommendations |
| 3 | [Deep Q-learning](course-3-unsupervised-learning-recommenders-rl/week-3/C3_W3_A1_Assignment.ipynb) | A Deep Q-Network with experience replay, to land a lunar lander |

## Course contents

### Course 1: Supervised Machine Learning: Regression and Classification
| Week | Topics |
|---|---|
| [Week 1](course-1-supervised-learning/week-1/) | Model representation, cost function, gradient descent |
| [Week 2](course-1-supervised-learning/week-2/) | Vectorization with NumPy, multiple linear regression, feature scaling, feature engineering, polynomial regression, scikit-learn |
| [Week 3](course-1-supervised-learning/week-3/) | Logistic regression, decision boundaries, logistic loss, overfitting, regularization |

### Course 2: Advanced Learning Algorithms
| Week | Topics |
|---|---|
| [Week 1](course-2-advanced-learning-algorithms/week-1/) | Neurons and layers, TensorFlow, forward propagation in NumPy |
| [Week 2](course-2-advanced-learning-algorithms/week-2/) | ReLU, softmax, multiclass classification, derivatives, backpropagation |
| [Week 3](course-2-advanced-learning-algorithms/week-3/) | Model evaluation and selection, bias and variance |
| [Week 4](course-2-advanced-learning-algorithms/week-4/) | Decision trees, tree ensembles (random forest, XGBoost) |

### Course 3: Unsupervised Learning, Recommenders, Reinforcement Learning
| Week | Topics |
|---|---|
| [Week 1](course-3-unsupervised-learning-recommenders-rl/week-1/) | K-means clustering, anomaly detection |
| [Week 2](course-3-unsupervised-learning-recommenders-rl/week-2/) | Collaborative filtering, content-based filtering, PCA |
| [Week 3](course-3-unsupervised-learning-recommenders-rl/week-3/) | State-action value function, Deep Q-learning |

## Notes

- Files ending in `_Soln` are the course's optional labs, which I worked through. The practice labs above contain my own implementations.
- The notebooks rely on helper files (`utils.py`, `public_tests.py` and others) from the course environment that aren't included here, so they're meant for viewing on GitHub rather than running as-is.

## Tools used

Python · NumPy · scikit-learn · TensorFlow / Keras · Matplotlib · Jupyter
