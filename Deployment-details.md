There are currently two prototype builds for this application.

On the deployment branch is a build that uses a shell script located in the ``.platform`` directory [here](https://github.com/Instantutor/Instantutor/blob/deployment/.platform/hooks/prebuild/00_build_front_end.sh) to build out the front end application and then configures ngnix to reverse proxy requests to the front end and back end. The problem with this build is that requests from the client do not actually get correctly proxied to the react router. This makes it so every time you reload the on a front end route that is not home you will get a 404 error.

On the docker branch is an application that instead uses docker containers and docker compose to set up the application. This configuration has not yet been deployed to AWS. The plan is to deploy using Elastic Container Service to deploy the docker images and Elastic Beanstalk, with all the containers to be deployed on a single Elastic Cloud Compute Instance. Some links to look into to that end are the following:
* https://aws.plainenglish.io/deploy-multi-container-docker-to-elastic-beanstalk-with-ci-cd-using-codepipeline-and-aws-ecr-d1d5be0aaa20
* https://medium.com/analytics-vidhya/deploying-a-multi-container-web-application-aws-elastic-beanstalk-c5f95d266842
* https://www.youtube.com/watch?v=HtWgb_vbyvY
* https://www.youtube.com/watch?v=nhqcecpi47s

The below is a guide for mern stack app deployment to digital ocean
* https://www.youtube.com/watch?v=DftsReyhz2Q