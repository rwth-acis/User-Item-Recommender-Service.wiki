#General information

The Web service provides a recommender system that can be accessed and used by external applications. It uses the [las2peer](https://github.com/rwth-acis/las2peer) peer-to-peer service framework for service deployment and it is backed by a database that stores users, items, ratings, tags and rating predictions. During development and testing a MySQL database was used, but using different database systems may be possible.

The Web service provides the following functionality:

* Initialize the database
* Add and remove users and items
* Retrieve a list of all users or items
* Add and remove rating and tagging events
* Retrieve all rating or tagging events for a given user or item
* Run the rating prediction with configurable algorithm and parameters
* Retrieve the rating prediction for a given user and item pair
* Retrieve a recommendation list for a given user of configurable length

#Starting the Web service
The Web service can be started using the _start_network.bat_ and _start_network.sh_ scripts which start a las2peer network and deploy the Web service. Open a command shell, navigate to the project folder and run `bin/start_network.bat` or `bin/start_network.sh`. The Web service can then be reached at _http://localhost:8080_.

#Initializing the database
When the Web service is running perform a GET request to _http://localhost:8080/api/initDb_. This will create the required tables in the database. Existing tables will not be overwritten. If you want to force overwriting of existing tables add a query parameter _force=true_ to the request.

#Web service API
The Web service's RESTful API follows to some extent the [Common Recommender REST API] (http://www.recsyswiki.com/wiki/Common_Recommender_REST_API) on the [ACM RecSys Wiki] (http://www.recsyswiki.com/). The provided resources and operations are documented using [Swagger] (http://swagger.io/). When the service is running, the Swagger JSON file is reachable at _http://localhost:8080/swagger.json_ and can be displayed using [SwaggerUI] (http://swagger.io/swagger-ui/):

![SwaggerUI interface](images/swagger.jpg)

#Return data format
Data returned by the Web service is encoded in JSON as in the following examples:

* List of users<br>
```
{
  "users": [
    {
      "userId": 3
    },
    {
      "userId": 5
    }
  ]
}
```
* List of items<br>
```
{
  "items": [
    {
      "itemId": 1
    },
    {
      "itemId": 7
    }
  ]
}
```
* List of (known) ratings for a given user<br>
```
{
  "userId": 1,
  "ratings": [
    {
      "itemId": 3,
      "rating": 3.5,
      "timestamp": 1330234863
    },
    {
      "itemId": 7,
      "rating": 3.5,
      "timestamp": 1330942587
    }
  ]
}
```
* List of taggings for a given item<br>
```
{
  "itemId": 4,
  "taggings": [
    {
      "tag": "fun",
      "userId": 1,
      "timestamp": 1330991358
    },
    {
      "tag": "comedy",
      "userId": 2,
      "timestamp": 1330942587
    }
  ]
}
```
* Rating prediction for given user and item<br>
```
{
  "userId": 3,
  "itemId": 2,
  "prediction": 2.59284
}
```
* Recommendation list for a given user<br>
```
{
  "userId": 2,
  "recommendations": [
    {
      "itemId": 4,
      "prediction": 2.88183,
      "rank": 1
    },
    {
      "itemId": 5,
      "prediction": 2.86442,
      "rank": 2
    },
    {
      "itemId": 2,
      "prediction": 2.85367,
      "rank": 3
    }
  ]
}
```

