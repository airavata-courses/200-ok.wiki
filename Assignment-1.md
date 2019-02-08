# 200-ok

## Pre-requisite :
### Python 3.5 : https://www.python.org/downloads/release/python-352/

### Java SE JDK 1.8 : https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

### Node v8.15.0 : https://www.npmjs.com/get-npm

### Maven : http://maven.apache.org
* [Download Guide](http://maven.apache.org/download.cgi)
* [Installation Guide](http://maven.apache.org/install.html)
* Check version: ```$ mvn -v```

### Pip3 : https://linuxize.com/post/how-to-install-pip-on-ubuntu-18.04/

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

(We hope at this point all the pre-requisite is already installed on your **Linux** machine)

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

Step 3 : Open yet another terminal to start python service:

```
cd ../../flask-api
pip3 install -r requirements.txt
python3 app.py
```

Step 4 : Now that all the services are running go to html_frontend and open Home.html in the browser