
## Updated Architecture Diagram
Find it here on the [Home Page](https://github.com/airavata-courses/200-ok/wiki)

## User Stories
Find it here on the [Home Page](https://github.com/airavata-courses/200-ok/wiki)

## Things achieved in this milestone
* CI/CD through Jenkins
* Implemented Hashicorp Consul for service registry
* RabbitMQ as a message broker for the API Gateway

## Improvements from Project 1

## Jenkins CI/CD steps
### Step -1:
* http://149.165.169.93:8080/ : Jenkins URL. Click this and you will go to the Jenkins page where you will be able to see all our builds. We are not giving access as you will see if the build is been created without logging in.
* There are three builds. build-add-parking, build-flask-api, and build-parking-garage.

### Step -2:
* Clone the GitHub repository
* Change the branch to develop using the following command
* git checkout develop
* make a dummy commit to this branch. OR you can add your name to the testing file to mention that you are making a dummy commit and push it.
* http://149.165.169.93:8080/ for Build deployment process.

## Website
* Hosted the website on http://149.165.169.93/ . Please do all the required testing from the UI

## Hashicorp Consul
Consul is a distributed service mesh to connect different services dynamically. In our system, we have 3 primary services running on a distributed network. Each service has at least 2 instances running so as to balance the load. Following are our services:
* Nodejs service running as `nodejs.service.consul`.
* Java service running as `java.service.consul`.
* Python service running as `python.service.consul`.

Each service instance is registered with a `consul client` which in turn connects to a central server making a complete network. Each service can connect to other services directly by using the consul service lookup rather than using the actual IP. This is useful in case a service dies, the control can be dynamically passed to another instance of the same service.

You can check our service registry UI by visiting our consul services [page](http://149.165.156.109:8500/ui/dc1/services).

## Challenges Faced
* The ssh connection did not work for all the nodes while connecting multiple nodes for pipeline
* Consul connections are slow. Takes time to hit the service.

***