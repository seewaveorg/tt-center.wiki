## JHipster
### JHipster is a development platform to generate, develop and deploy Spring Boot + Angular/React Web applications and Spring microservices. 
https://www.jhipster.tech/#/opts

## Sample & Sources
You can checkout a sample generated Angular application here.
https://github.com/jhipster/jhipster-sample-app
You can checkout a sample generated React application here.
https://github.com/jhipster/jhipster-sample-app-react
JHipster is Open Source, and all development is done on GitHub

Pre Requirement
1. Java Installation
2. mvn installation
3. node installation

`sudo apt install nodejs`

`sudo apt install npm`

`sudo apt install nodejs-legacy`

4. Update node

`wget https://nodejs.org/dist/v8.10.0/node-v8.10.0-linux-x64.tar.xz`

`sudo apt-get install xz-utils .`

`sudo apt update`

`sudo tar -C /usr/local --strip-components 1 -xJf node-v8.10.0-linux-x64.tar.xz`

Update Node Using a Package Manager
If nvm isn’t for you, a package manager is your next best bet. Node package manager, or npm, helps you discover, share, and use code, along with managing dependencies.

Node comes with npm pre-installed, but the manager is updated more frequently than Node. Run npm -v to see which version you have, then npm install npm@latest -g to install the newest npm update. Run npm -v again if you want to make sure npm updated correctly.

To update Node, you’ll need npm’s handy n module. Run this code to clear npm’s cache, install n, and install the latest stable version of Node:


`sudo npm cache clean -f`

`sudo npm install -g n`

`sudo n stable`



To install the latest release, use n latest. 
Alternatively, you can run n #.#.# to get a specific Node version.


## JHipster quick start
* Install JHipster 
`npm install -g generator-jhipster`
* Create a new directory and go into it 
`mkdir myApp && cd myApp`
* Run JHipster and follow instructions on screen 
`jhipster`
* Model your entities with JDL Studio and download the resulting jhipster-jdl.jh file
* Generate your entities with 
`jhipster import-jdl jhipster-jdl.jh`

## Goal
Our goal is to generate for you a complete and modern Web app or microservice architecture, unifying:
* 
* A high-performance and robust Java stack on the server side with Spring Boot
* A sleek, modern, mobile-first front-end with Angular, React and Bootstrap
* A robust microservice architecture with the JHipster Registry, Netflix OSS, the Elastic Stack and Docker
* A powerful workflow to build your application with Yeoman, Webpack and Maven/Gradle

