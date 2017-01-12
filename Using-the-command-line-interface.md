# General usage

The recommender system command line interface was designed for the evaluation of recommender algorithms on a computing cluster. Therefore all settings regarding the evaluation can be provided on the command line and no interaction with the application is needed.

The command line interface is started using the _recommender_cli.sh_ shell script. Open a command shell, navigate to the project directory and run `bin/recommender_cli.sh`. If run without parameters then an evaluation on the default dataset file (datasets/ratings.txt) using the default recommender algorithm (ItemKNN) is performed.

The following example runs an evaluation using a Movielens dataset file located at _datasets/ratings-ml-10k.txt_ using a time-dependent evaluation protocol with five evaluation instances/folds on the TCNSVD recommender model with DMID community detection:

```
bin/recommender_cli.sh --dataset-type movielens
                       --ratings-file datasets/ratings-ml-10k.txt
                       --eval-type timecv
                       --eval-folds 5
                       --rec-algo TCNSVD
                       --cd-algo DMID
```

# List of options

|Parameter|Options|Description|
|---|---|---|
|--ratings-file &lt;file&gt;|   |File containing the rating information|
|--tags-file &lt;file&gt;|   |File containing tagging information|
|--dataset-type &lt;type&gt;|filmtrust, movielens, netflix|Type of dataset|
|--rec-algo &lt;algorithm&gt;|ItemKNN, WRMF, SVD,<br>NSVD, TSVD, TNSVD,<br>CNSVD, TCNSVD, CNSVDFast,<br>TCNSVDFast|Rating estimation algorithm|
|--cd-algo &lt;algorithm&gt;|WT, DMID, SLPA|Community detection algorithm|
|--cd-wt-steps &lt;num&gt;||Walktrap steps parameter|
|--cd-dmid-iter-bound &lt;num&gt;||DMID leadership iteration bound|
|--cd-dmid-prec-fact &lt;num&gt;||DMID leadership precision factor|
|--cd-dmid-prof-delta &lt;num&gt;||DMID profitability delta parameter|
|--cd-max-oc||Maximum number of communities per user/item (-1 for no restriction)|
|--graph-method &lt;method&gt;|knn, tags|Method to use for graph construction|
|--graph-knn-k &lt;num&gt;||Number of neighbors for k-nearest neighbor graph construction|
|--graph-knn-sim &lt;measure&gt;|cosine, pearson, JMSD|Similarity measure to use for k-nearest neighbor graph construction|
|--rec-factors||Factor size for matrix factorization|
|--rec-iters||Number of iterations for iterative learning|
|--rec-learn-rate||Learning rate gamma for iterative learning|
|--rec-learn-rate-n||Learning rate gamma (neighborhood) for iterative learning|
|--rec-learn-rate-f||Learning rate gamma (factors) for iterative learning|
|--rec-learn-rate-c||Learning rate gamma (community baseline) for iterative learning|
|--rec-learn-rate-cn||Learning rate gamma (community neighborhood) for iterative learning|
|--rec-learn-rate-cf||Learning rate gamma (community factors) for iterative learning|
|--rec-learn-rate-mu||Learning rate gamma (mu/phi/psi parameters) for iterative learning for time-aware models|
|--rec-lambda||Regularization factor lambda for iterative learning|
|--rec-lambda-b||Regularization factor lambda (baseline) for iterative learning|
|--rec-lambda-n||Regularization factor lambda (neighborhood) for iterative learning|
|--rec-lambda-f||Regularization factor lambda (factors) for iterative learning|
|--rec-lambda-c||Regularization factor lambda (community baseline) for iterative learning|
|--rec-lambda-cn||Regularization factor lambda (community neighborhood) for iterative learning|
|--rec-lambda-cf||Regularization factor lambda (community factors) for iterative learning|
|--rec-beta||Parameter beta for time-aware recommendation models|
|--rec-bins||Number of time bins for time-aware recommendation models|
|--rec-tcnsvd-cbins||Number of time bins for community detection, i.e. to capture community drift|
|--rec-wrmf-alpha||Alpha parameter for WRMF algorithm|
|--rec-knn-sim||Similarity measure to use for k-nearest neighbor recommendation algorithm|
|--rec-knn-shrink||Shrink parameter for k-nearest neighbor recommendation algorithm|
|--rec-knn-k||Number of neighbors for k-nearest neighbor recommendation algorithm|
|--eval-type|cv, timecv|Use k-fold cross validation or time-aware evaluation protocol|
|--eval-folds||Number of folds used for cross validation and time-aware evaluation|
|--eval-train-ratio||Ratio of training to testing data (number of days) to use for time-aware evaluation|
|--eval-fold-size||Length of time range to use for each fold for time-aware evaluation relative to total dataset time range|
|--eval-parallel|true, false|Perform evaluation of folds in parallel|

