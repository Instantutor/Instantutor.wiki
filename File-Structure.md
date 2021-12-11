In general the primary files for development are client and server, these directories contain the front end and back end. The first two directories are related to deployment and should generally be avoided unless you would like to manually deploy to AWS.

* [``.elasticbeanstalk/``](https://github.com/Instantutor/Instantutor/tree/main/.elasticbeanstalk)
    * ``.ebignore`` Files to be ignored when deploying updates to the EC2 instance
    * ``config.yml`` The configuration file for AWS deployment
* [``.platform/``](https://github.com/Instantutor/Instantutor/tree/main/.platform)
    * [``hooks/prebuild/``](https://github.com/Instantutor/Instantutor/tree/main/.platform/hooks/prebuild)
        * ``00_build_front_end.sh`` Script to build the front end of the application on the EC2 instance
    * [``ngnix/conf.d/elasticbeanstalk/``](https://github.com/Instantutor/Instantutor/tree/main/.platform/nginx/conf.d/elasticbeanstalk)
        * ``00_application.conf`` Configuration file for NGNIX to run the API
        * ``01_application.conf`` Configuration file for NGNIX to proxy requests to the Client
* [``client/``](https://github.com/Instantutor/Instantutor/tree/main/client)
    * [``public/``](https://github.com/Instantutor/Instantutor/tree/main/client/public) Contains public, statically served files
    * [``src/``](https://github.com/Instantutor/Instantutor/tree/main/client/src)
        * [``actions/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/actions)
           * ``[action].js`` Files that perform actions calling the API and manipulating the global redux state
        * [``components/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components)
           * [``auth/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/auth) Components for logging in and registering
           * [``calendar/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/calendar) Components for calendar module
           * [``dashboard/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/dashboard) Components for the main dashboard
           * [``finalize-requests/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/finalize-requests) Components for use upon finalization of requests
           * [``layout/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/layout) Miscellaneous components for general use across different pages eg. spinner, navbar, 404 page, etc...
           * [``peer-requests/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/peer-requests) Components for requests received from students by tutors
           * [``profile-forms/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/profile-forms) Components for the creating and editing user profile
           * [``profile/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/profile) Components to display the user profile
           * [``routing/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/routing) Components to define front end routes
           * [``search/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/search) Components for the search module
           * [``user-requests/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/components/user-requests) Components for requests made by the user
        * [``img/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/img) Images to use on the front end website
        * [``reducers/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/reducers)
            * ``index.js`` A file defining the global redux store
            * ``[reducer].js`` Files containing reducers which manage state
        * [``utils/``](https://github.com/Instantutor/Instantutor/tree/main/client/src/utils)
            * ``[utility].js`` Files containing utility functions to be used in other locations
        * ``App.js`` A file containing the main react component that renders all other react components
        * ``index.css`` A file containing the global CSS styling
        * ``index.js`` A file that calls the App.js file
        * ``store.js`` A file to setup the redux store
    * ``Dockerfile`` A file that describes the docker image
    * ``package.json`` Contains a list of dependencies, scripts, and other information for node on which react is run
* [``design/``](https://github.com/Instantutor/Instantutor/tree/main/design)
    * ``Instantutor Database Structure.drawio`` Contains a diagram of the database (*Outdated)
    * ``request-life-cycle.PNG`` A detailed draft for the request life cycle
* [``server/``](https://github.com/Instantutor/Instantutor/tree/main/server)
    * [``config/``](https://github.com/Instantutor/Instantutor/tree/main/server/config)
        * ``courses.json`` Contains a list of all the courses at RPI
        * ``db.js`` File that contains the function to connect to the database
        * ``default.json`` Important information
    * [``middleware/``](https://github.com/Instantutor/Instantutor/blob/main/server/middleware/)
        * ``[middleware name].js`` Files that export middleware to be used in other locations
    * [``models/``](https://github.com/Instantutor/Instantutor/tree/main/server/models)
        * ``[schema name].js`` Files that define database models
    * [``routes/``](https://github.com/Instantutor/Instantutor/tree/main/server/routes)
        * [``api/``](https://github.com/Instantutor/Instantutor/tree/main/server/routes/api)
            * ``[route].js`` Files that define the CRUD API routes
    * [``utils/``](https://github.com/Instantutor/Instantutor/tree/main/server/utils)
        * ``utilities.js`` Contains utility functions
    * ``.dockerignore`` A file to describe what files to ignore in the creation of the docker image
    * ``Dockerfile`` A file that describes the docker image
    * ``package.json`` Contains a list of dependencies, scripts, and other information for node
    * ``server.js`` Main node file that starts the server and runs the routes with important middleware
* ``.gitignore`` Contains files to be ignored when pushing to github
* ``LICENSE`` Open source license
* ``README.md`` Read me file for the repository
* ``README_Commands.txt`` A file containing useful commands for development
* ``docker-compose.yml`` A file that allows for easy deployment of docker images