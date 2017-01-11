The Web service provides a recommender system that can be accessed and used by external applications. It uses the [las2peer](https://github.com/rwth-acis/las2peer) peer-to-peer service framework for service deployment and it is backed by a database that stores users, items, ratings, tags and rating predictions. During development and testing a MySQL database was used, but using different database systems may be possible.

The Web service provides the following functionality:

* Add and remove users and items
* Retrieve a list of all users or items
* Add and remove rating and tagging events
* Retrieve all rating or tagging events for a given user or item
* Run the rating prediction with configurable algorithm and parameters
* Retrieve the rating prediction for a given user and item pair
* Retrieve a recommendation list for a given user of configurable length

The Web service can be started using the _start_network.bat_ and _start_network.sh_ scripts which start a las2peer network and deploy the Web service. Open a command shell, navigate to the project folder and run `bin/start_network.bat` or `bin/start_network.sh`. The Web service can then be reached at _http://localhost:8080_.

The provided resources and operations are documented using [Swagger] (http://swagger.io/). The Swagger JSON file is reachable at _http://localhost:8080/swagger.json_ and can be displayed using [SwaggerUI] (http://swagger.io/swagger-ui/):

![SwaggerUI interface](images/swagger.jpg)