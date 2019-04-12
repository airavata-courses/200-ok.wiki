> Note for Reviewers:
Focus of this project is to build a scalable and highly fault tolerant web application. You might find some UI issues, which are planned to be fixed for next milestone. We would really appreciate if you could help us find issues/bugs with our backend architecture or functionalities included in the current milestone.

## Revised architecture diagram and user stories

Check [home page](https://github.com/airavata-courses/200-ok/wiki)

## Task accomplished in this milestone

* Docker Containers
* Kubernetes Master-Slave integration
* Jenkins CI/CD 
* Fault tolerance using Kube Monkey
* Load Testing using JMeter


***

### Docker Containers

We used DockerHub as Docker Registry and every time when new code is pushed to the develop branch, we build new Docker images from the Dockerfile for each microservice and push it to the docker hub.
We have docker images for:
1. Java service - getting all locations
2. Flask service - checking availability and reserving spot
3. Node service - Adding parking garages and getting all the garages by one owner.

### Kubernetes Cluster Master-Slave integration

We set up the Kubernetes cluster in the master-slave mode to deploy the microservices. It is connected to the DockerHub and whenever a new image is pushed in the registry, kubernetes pull that image and deploy it on the cluster

### Jenkins CI/CD 

Each microservice has a pipeline and whenever new code is pushed to the develop branch, Jenkins test the new build and deploys it to the Kubernetes cluster.
1. On git push to develop, Jenkins first tests the new code
2. If the tests pass, Jenkins executes commands to make docker images for the specific microservices and create an image for the particular service.
3. Jenkins then pushes the docker image to docker registry, in our case Docker hub
4. After it is successfully pushed to the Docker hub, kubernetes cluster pull the new image and deploys it on the worker nodes

***

## Improvements from Milestone 2 :
* CI/CD for the complete application is achieved. 
* All the dependency issues that were faced before on starting services on different machines is solved using Docker.
* We can be assured that the environment in the testing environment is the same as the production environment.
* Project is more scalable than before

## Jenkins server
Our jenkins server is running on http://149.165.169.93:8080/ 

> Peer reviewers, please use below mentioned credentials:

>username: peer-review
password: peerreview

You can check the commit on develop branch in [testingJenkins](https://github.com/airavata-courses/200-ok/blob/develop/testing_jenkins) file and see that all the pipelines are deployed.

## Website 
Our website is hosted on http://149.165.169.93/

### Fault tolerance using Kube Monkey

Kubernetes deletes pods randomly for deployment. In the logs we can see that Kube monkey randomly scheduling and killing pods. We have whitelisted services and in specific intervals kubemonkey deletes pods. We can see that after deletion it makes another pod so as to maintain the count of replica. 

>Reviewers can use command to ```watch kubectl logs kube-monkey-65b58769d4-9gzzq -n kube-system```   
to look at the logs of kube-monkey and how it deletes and creates pods

![kube monkey logs](https://github.com/airavata-courses/200-ok/blob/master/kube%20monkey%20logs.png)

### Load Testing using JMeter

Performed load balancing testing for all services simultaneously. Created test plan to measure throughput and error rate against 5000,10000,15000 requests on 3 and 5 instances with 10 seconds as ramp-up time.


#### Performance results for 5000 requests on 3 instances:
![Summary Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/3-5000-1.PNG)
![Graph Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/3-5000-2.PNG)
![Response Codes per sec](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/3-5000-3.PNG)

#### Performance results for 10000 requests on 3 instances:
![Summary Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/3-10000-1.PNG)
![Graph Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/3-10000-2.PNG)
![Response Codes per sec](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/3-10000-3.PNG)

#### Performance results for 15000 requests on 3 instances:
![Summary Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/3-15000-1.PNG)
![Graph Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/3-15000-2.PNG)
![Response Codes per sec](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/3-15000-1.PNG)

### Summary Results for 3 instances:

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|    5000 	|  0.03 	|   196.6 	|
|    10000 	|   0.15 	|  104.0|
|    15000	|  3.94 	|   118.3	|


#### Performance results for 5000 requests on 5 instances:
![Summary Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/1.PNG)
![Graph Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/5000-1.PNG)
![Response Codes per sec](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/5000-2.PNG)

#### Performance results for 10000 requests on 5 instances:
![Summary Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/10000-1.PNG)
![Graph Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/10000-2.PNG)
![Response Codes per sec](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/10000-3.PNG)

#### Performance results for 15000 requests on 5 instances:
![Summary Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/15000-1.PNG)
![Graph Report](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/15000-2.PNG)
![Response Codes per sec](https://github.com/airavata-courses/200-ok/blob/develop/JMeter/15000-3.PNG)

### Summary Results for 5 instances:

|   Requests	|  Error Rate (%) |  Throughput(per second) 	|
|:--:	|:---:	|:---:	|
|    5000 	|  0.05 	|   211.1 	|
|    10000 	|   0.17 	|  56.0 	|
|    15000	|  5.18 	|   139.3	|


## Challenges Faced:

**Kubernetes** Setup We faced a lot and lot of issues in setting up the cluster. We were not able to access the services on master ip, but they were running properly on slave nodes.

**Docker** containers take a lot of space and all the services had to be deployed separately as they were in a different language.

**Kube monkey** not enough documentation is available online to access this tool

**JMeter** the application seems to have some bugs when multiple requests uses the same header. Also, Jmeter needs a very good system so as to complete all the requests.