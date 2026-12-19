# Choosing an algorithm: the SageMaker built-ins

**Why it matters:** the exam describes a business problem and expects the algorithm. Work out the type of problem first and the list gets short.

<div class="dia"><svg viewBox="0 0 640 124" role="img" aria-label="Decision path: if you have labels, use classification or regression; without labels, use clustering, anomaly detection or dimensionality reduction."><rect class="y" x="10" y="8" width="189" height="46"/><text x="22" y="27" class="ty">Labels?</text><text x="22" y="45" class="ty">yes</text><line class="ln" x1="199" y1="31" x2="225" y2="31"/><path class="f" d="M218 27L225 31L218 35z"/><rect class="b" x="225" y="8" width="189" height="46"/><text x="237" y="27">Category: classify</text><rect class="b" x="441" y="8" width="189" height="46"/><text x="453" y="27">Number: regression</text><rect class="y" x="10" y="66" width="189" height="46"/><text x="22" y="85" class="ty">Labels?</text><text x="22" y="103" class="ty">no</text><line class="ln" x1="199" y1="89" x2="225" y2="89"/><path class="f" d="M218 85L225 89L218 93z"/><rect class="b" x="225" y="66" width="189" height="46"/><text x="237" y="85">Groups: k-means</text><rect class="b" x="441" y="66" width="189" height="46"/><text x="453" y="85">Odd ones: RCF</text></svg></div>

## Match the problem
| Problem | Built-in algorithm |
|---|---|
| Yes/no, category or number from a **table** | **XGBoost** (first choice), **Linear Learner**, LightGBM, CatBoost, AutoGluon |
| Find groups without labels | **K-Means** |
| "Most similar items decide" | **K-Nearest Neighbors (k-NN)** |
| Spot unusual points, no labels | **Random Cut Forest (RCF)** |
| Forecast **many related time series** | **DeepAR** |
| Fewer columns, keep the information | **PCA** |
| Recommendations from very sparse data | **Factorization Machines** |
| Topics in documents, no labels | **LDA** |
| Fast text classification or word vectors | **BlazingText** |
| Label a whole image | **Image Classification** |
| Find objects with **boxes** | **Object Detection** |
| Label **every pixel** | **Semantic Segmentation** |

## The ones to know best
- **XGBoost**: builds many small decision trees, each one correcting the last (**gradient boosting**). Strong on tabular data, no scaling needed. On CPU it is **memory-bound**, so pick a general-purpose instance (M5) over a compute-optimized one.
- **Linear Learner**: classification or regression with a straight-line model. Quick and easy to explain.
- **DeepAR**: one recurrent neural network trained across many series, so it can forecast a **new product** with little history. ARIMA and ETS fit one model per series.
- **RCF**: gives each point an anomaly score. Unsupervised.

## Interpretability
Some decisions must be explained, such as credit or medical ones. Linear models and small decision trees explain themselves. Large ensembles and neural networks need extra tools such as SHAP. If the question says "must explain each prediction simply", prefer the simple model when its accuracy is close.

## No-code and SQL options
- **SageMaker Canvas** (with Autopilot, AutoML): trains and compares many models without code.
- **Amazon Redshift ML**: `CREATE MODEL` in SQL; SageMaker AI trains behind the scenes.
- **SageMaker JumpStart**: pre-trained models and solution templates to deploy or fine-tune.

## Exam traps
- K-**Means** clusters without labels; K-**NN** needs labeled data.
- "Outline of the tumour, pixel by pixel" → semantic segmentation, not object detection.
- A small table of numbers doesn't need a foundation model. XGBoost is cheaper, faster and usually better.

## Recap
- Labels → XGBoost or Linear Learner. No labels → K-Means, RCF, PCA, LDA.
- DeepAR for many related time series.
- Choose the simplest model that meets the need, especially when decisions must be explained.
