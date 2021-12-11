In general the primary files for development are client and server. These directories contain the front end and backend 

* [``/server``](https://github.com/Instantutor/Instantutor/tree/main/server)
    * [``/config``](https://github.com/Instantutor/Instantutor/tree/main/server/config)
        * ``courses.json`` Contains a list of all the courses at RPI
        * ``db.js`` File that contains the function to connect to the database
        * ``default.json`` Important information
    * [``/middleware``](https://github.com/Instantutor/Instantutor/blob/main/server/middleware/)
        * ``[middleware name].js`` Files that export middleware to be used in other locations
    * [``/models``](https://github.com/Instantutor/Instantutor/tree/main/server/models)
        * ``[schema name].js`` Files that define database models
    * [``/routes``](https://github.com/Instantutor/Instantutor/tree/main/server/routes)
        * [``/api``](https://github.com/Instantutor/Instantutor/tree/main/server/routes/api)
            * ``[route].js`` Files that define the CRUD API routes
    * [``/utils``](https://github.com/Instantutor/Instantutor/tree/main/server/utils)
        * ``utilities.js`` Contains utility functions
    * ``.dockerignore`` A file to describe what files to ignore in the creation of the docker image
    * ``Dockerfile`` A file that describes the docker image
    * ``package.json`` Contains a list of dependencies, scripts, and other information for node
    * ``server.js`` Main node file that starts the server and runs the routes with important middlewares