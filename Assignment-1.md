# 200-ok

## Description:
Completely automated web application to find the perfect parking spot

## User Stories:
* Login and Registration of Garage Owners
* Adding new parking garages
* Listing Parking Garages of respective owner
* Searching for parking spot
* Reserving the Parking spot

## Napkin Diagram:
![Napkin Diagram](https://github.com/airavata-courses/200-ok/blob/master/Napkin%20Diagram%20copy.png)

## Architecture Diagram:
![Architecture Diagram](https://github.com/airavata-courses/200-ok/blob/master/architecture_diagram.jpeg)

## Pre-requisites 👍 
### Python 3.5 : [Download](https://www.python.org/downloads/release/python-352/) | [Install](https://realpython.com/installing-python/)

### Java SE JDK 1.8 : [Download](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) | [Install](https://www3.ntu.edu.sg/home/ehchua/programming/howto/JDK_Howto.html)

### Node v8.15.0 : [Download](https://www.npmjs.com/get-npm) | [Install](https://www.taniarascia.com/how-to-install-and-use-node-js-and-npm-mac-and-windows/)

### Maven : [Download](http://maven.apache.org/download.cgi) | [Install](http://maven.apache.org/install.html) 

* To check if you already have maven installed, check for the version by typing the following command in your terminal: ``$ mvn -v``
* If this message: `` -bash: mvn: command not found  `` is displayed, you need to install maven.
* Use homebrew to install maven with the following command `` brew install maven ``

### Pip3 : [Install](https://www.makeuseof.com/tag/install-pip-for-python/)

We suggest to use Linux based operating system(MacOs or Ubuntu)


## Steps to clone the Repository:

### Repository Setup:

Clone The Repo: https://github.com/airavata-courses/200-ok

`git clone https://github.com/airavata-courses/200-ok.git`

Change directory to 200-ok/

`cd 200-ok/`

Checkout branch to Development

```
git fetch

git checkout release-1.0.0
```

### Start Services:

(We hope at this point all the pre-requisites have been already installed on your **Linux** machine)

Step 1: Set up Search and filter

Change directory to `add_parking_api/` and do the following

```
cd add-parking-api
npm install
npm start
```

Step 2: Open another terminal to start spring service:

```
cd ../java_api/park-my-car
mvn clean install
mvn spring-boot:run
```
If you get runtime error related to plugin repositories, try cleaning maven cache.
```
mvn -U clean spring-boot:run
```

Step 3 : Open yet another terminal to start python service:

Before starting service we will setup python virtual environment:

`
cd flask-api/
`

Install python package virtualenv:

`
pip install virtualenv
`

Additional installation for Windows:

`
pip install virtualenvwrapper-win
`

Create searchfilter-env Environment for linux and mac : 

`
python3 -m venv flaskapi-env
`

Create flaskapi-env Environment for Windows : 

`
mkvirtualenv flaskapi-env
`

Start python virtual environment :- For Linux and MAC:

`
source flaskapi-env/bin/activate
`

Next, install requirements:

`
pip3 install -r requirements.txt
`

run Python file:

`
python3 app.py
`

Step 4 : Now that all the services are running go to html_frontend and open index.html in the browser