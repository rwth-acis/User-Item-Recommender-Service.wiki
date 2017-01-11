# Building the User-Item Recommender Service

## Short instructions
1. Import the project into Eclipse
1. Build using _build.xml_ with target _get_deps_
1. Manually add yFiles library _y.jar_ to the lib directory
1. Build using _build.xml_ with target _all_
1. Set JDBC parameters in file _etc/i5.las2peer.services.recommender.RecommenderMain.properties_
1. Run the Web service using _bin/start_network.sh_ or _bin/start_network.bat_
1. Run the CLI application using _bin/recommender_cli.sh_


## Detailed instructions

1. **Download project from GitHub and import into Eclipse**

    Go to the [project main page] (https://github.com/rwth-acis/User-Item-Recommender-Service), click the "Clone or download" button on the top right and select "Download ZIP". Save and extract the file to a location of your choice. Open Eclipse, select File->Import and then General-> Exising Projects into Workplace. Select as root directory the directory where you extracted the ZIP.

2. **Get dependencies**

    To automatically download the dependencies, the build process needs to be run with the target _get_deps_. In Eclipse right-click on the file _build.xml_ and select Run As->Ant Build... From the list of targets select _get_deps_, deselect the target all and click run.

    One dependency (yFile _y.jar_) cannot be automatically downloaded and needs to be added manually. The ACIS group at RWTH Aachen has a licence for the yFiles library, so if you are affiliated with the ACIS group you may obtain the library from there. Copy the y.jar file to the lib directory.
After all dependencies were added, Eclipse should indicate no more errors for the project.

3. **Build**

    To build the project, run the build process with the target all. Right-click on the _build.xml_ file, select Run As->Ant Build, select only the target all and click run. The project is now compiled and scripts to run the application are generated.

4. **Configure database connectivity**

    In Eclipse open the file _etc/i5.las2peer.services.recommender.RecommenderMain.properties_ and set the parameters according to your database setup. The following parameters need to be set:

    * `jdbcDriverClassName=com.mysql.jdbc.Driver`
    * `jdbcUrl=jdbc:mysql://localhost:3306/`
    * `jdbcSchema=Recommender`
    * `jdbcLogin=user`
    * `jdbcPass=password`

    The recommender system was developed and tested using a MySQL database (version 5.6.31). Using the above settings, the MySQL service must be reachable on port 3306 on the same machine (localhost), a schema named Recommender must be created and a user with the following privileges on that schema must be added: CREATE, DELETE, INSERT, DROP, SELECT, UPDATE. The schema should be empty, tables can be created using the Web service.

5. **Run the Web Service**

    Start a command shell and navigate to the project directory. On Windows run `bin/start_network.bat` and on Linux run `bin/start_network.sh` to start the las2peer network and the recommender service. By default the Web service is reachable on port 8080. This can be changed by editing the _/etc/i5.las2peer.webConnector.WebConnector.properties_ file. Usage of the Web service is described [here] (https://github.com/rwth-acis/User-Item-Recommender-Service/wiki/Using-the-Web-service).

6. **Run the CLI application**

    Start a command shell and navigate to the project directory. Run `bin/recommender_cli.sh`. If run without parameters then an evaluation on the default dataset file (_datasets/ratings.txt_) using the default recommender algorithm (_ItemKNN_) is performed. More details on using the CLI application are given [here] (https://github.com/rwth-acis/User-Item-Recommender-Service/wiki/Using-the-CLI-application).
