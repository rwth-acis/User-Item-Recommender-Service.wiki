# About the User-Item Recommender Service
The User-Item Recommender Service is a Web based recommender system implementing several recommender algorithms, including time-aware and community-aware algorithms. It is based mainly on the [LibRec] (http://www.librec.net/) Java recommender system library and on the [LAS2peer] (https://github.com/rwth-acis/LAS2peer) peer-to-peer service development and deployment framework.

The algorithms available through the Web service are:
* SVD++
* Time-aware SVD++
* Neighborhood-integrated SVD++
* Time-aware neighborhood-integrated SVD++
* Community-aware neighborhood-integrated SVD++
* Time-aware and community-aware neighborhood-integrated SVD++
* Community-aware neighborhood-integrated SVD++ (Fast)
* Time-aware and community-aware neighborhood-integrated SVD++ (Fast)
* WRMF
* Item-based k-NN
* Item Mean

For information on the SVD++ algorithms, see the following papers:
* Koren, 2008, Factorization Meets the Neighborhood: A Multifaceted Collaborative Filtering Model
* Koren, 2009, Collaborative Filtering with Temporal Dynamics

The community-aware algorithms are our own extensions to the SVD++ algorithms, making use of information from user and item communities detected by analysing user-item ratings or tags.

In principle, LibRec supports many more algorithms. Extending the project, these can be made available via Web service as well.

In addition to the Web service, this project also include a command line application that can be used for the evaluation of recommender algorithms.

For more information see the following pages:
* [Build Process] (https://github.com/rwth-acis/User-Item-Recommender-Service/wiki/Build-Process):
Getting started and building the project
* [Using the Web service] (https://github.com/rwth-acis/User-Item-Recommender-Service/wiki/Using-the-Web-service):
How to use the Web sercice
* [Using the CLI] (https://github.com/rwth-acis/User-Item-Recommender-Service/wiki/Using-the-command-line-interface):
How to use the command line interface

