## Pre-Requisites

* MySql & MySql Workbench are installed

## Creating the Database and Setting Up Connection
To open mysql command line tools run: sudo mysql --password (when prompted, enter root password you created earlier)
In mysql command line run create database db_ultigreen; This creates a local instance of the ultigreen database.
In the mysql command line tool enter USE db_ultigreen to select the database.

In src/main/resources folder create an application.properties file (this is added to the .gitignore so that everyone has a unique file) that contains:
spring.jpa.hibernate.ddl-auto=create
spring.datasource.url=jdbc:mysql://localhost:3306/db_ultigreen
spring.datasource.username=root
spring.datasource.password=pw
Where pw is your password from earlier. The ddl-auto= option can be configured to your choosing, depending on how you’re working on the application:

none This is the default for MySQL, no change to the database structure.
update Hibernate changes the database according to the given Entity structures.
create Creates the database every time, but don’t drop it when close.
create-drop Creates the database then drops it when the SessionFactory closes.

Go ahead and run the UltiGreen application. You can run ./gradlew build --stacktrace && java -jar build/libs/demo-0.0.1-SNAPSHOT.jar but you can run it with whatever options you want (if there are errors i just like the full stacktrace printed to my terminal)
Alternatively: ./gradlew bootRun

## Generating Test Tables
You can test the existence of the database by looking in the workbench or with requests to AdminController. Additionally, you can generate tables with test/dummy data with AdminController.
Running GET requests on /admin/generate/user-table /admin/generate/transportation-footprint-table 
/admin/generate/dining-footprint-table
/admin/generate/reusables-footprint-table
will generate data for the user, transportation, dining, and reusables tables respectively.

(This guide)[https://spring.io/guides/gs/accessing-data-mysql/] has good specific examples on how to do requests via curl (note-- in order to change the request type make sure to add the -X TYPE option to the curl command).

Example POST Request: curl -X POST 'localhost:8080/users/signup?name=First&password=yikes'
You can also use (Postman)[https://www.getpostman.com/] to directly write JSON (which is much easier for testing requests that require an object or array to be passed in). Feel free to ask Lauren if you have questions about using Postman.

## Troubleshooting
If you get the error “Authentication plugin ‘caching_sha2_password’ cannot be loaded,” then try following the steps described here.

If you run a mysql command and get “command not found,” try setting the path to your mysql bin folder. See the top upvoted response for this stackoverflow post.

If you’d prefer to use the workbench UI or can’t get the command line tools to work try following this stackoverflow post: https://stackoverflow.com/questions/5515745/create-a-new-database-with-mysql-workbench