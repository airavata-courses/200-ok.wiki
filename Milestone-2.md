# Milestone 2
***
## Updated Architecture Diagram
![Distributed Architecture Diagram](https://github.com/airavata-courses/200-ok/blob/develop/Distributed%20Architecture%20Diagram.jpeg)


## Things achieved in this milestone:
* CI/CD through Jenkins
* Implemented Hashicorp Consul for service registry
* RabbitMQ as a message broker for the API Gateway

## Jenkins CI/CD steps:
### Step -1:
* Request any of the team members to create Jenkins user id and password. forward your full name and email id as your details. These details are required for monitoring the job build sequence for Continuous Deployment.
* http://149.165.171.36:8080 : Jenkins URL. Log in with the user Id and password provided to you.
These are the jobs for building and deploying our project. 
* There are three builds. build-add-parking, build-flask-api, and build-parking-garage.

### Step -2:
* Clone the GitHub repository
* Change the branch to develop using the following command
* git checkout develop
* make a dummy commit to this branch. OR you can add your name to the testing file to mention that you are making a dummy commit and push it.
* http://149.165.171.36:8080 for Build deployment process.

## Hashicorp Consul:
* You can check our service registry UI by entering the URL: http://149.165.157.125:8500