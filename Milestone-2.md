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
* http://149.165.171.36:8080 : Jenkins URL. Click this and you will go to the Jenkins page where you will be able to see all our builds. We are not giving access as you will see if the build is been created without logging in.
* There are three builds. build-add-parking, build-flask-api, and build-parking-garage.

### Step -2:
* Clone the GitHub repository
* Change the branch to develop using the following command
* git checkout develop
* make a dummy commit to this branch. OR you can add your name to the testing file to mention that you are making a dummy commit and push it.
* http://149.165.171.36:8080 for Build deployment process.

## Website
* Hosted the website on http://149.165.171.36 . Please do all the required testing from the UI
## Hashicorp Consul:
* You can check our service registry UI by entering the URL: http://149.165.156.109:8500/ui