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

Now reboot the pc

`sudo init 6`

Then check the version\
`node --version`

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
`sudo npm install -g generator-jhipster`
* Create a new directory and go into it 
`mkdir myApp && cd myApp`
* Run JHipster and follow instructions on screen 
`sudo jhipster`

`
 _______________________________________________________________________________________________________________
# Installation Configuration should be provided.

WARNING! Java 1.8 is not found on your computer. Your Java version is: 9.0.1

? May JHipster anonymously report usage statistics to improve the tool over time? No

? Which *type* of application would you like to create? Monolithic application (recommended for simple projects)

? What is the base name of your application? agent

? What is your default Java package name? com.seewave.agent

? Do you want to use the JHipster Registry to configure, monitor and scale your application? No

? Which *type* of authentication would you like to use? JWT authentication (stateless, with a token)

? Which *type* of database would you like to use? SQL (H2, MySQL, MariaDB, PostgreSQL, Oracle, MSSQL)

? Which *production* database would you like to use? MySQL

? Which *development* database would you like to use? H2 with disk-based persistence

? Do you want to use the Spring cache abstraction? Yes, with the Ehcache implementation (local cache, for a single node)

? Do you want to use Hibernate 2nd level cache? Yes

? Would you like to use Maven or Gradle for building the backend? Maven

? Which other technologies would you like to use? 

? Which *Framework* would you like to use for the client? Angular

? Would you like to enable *SASS* stylesheet preprocessor? No

? Would you like to enable internationalization support? Yes

? Please choose the native language of the application English

? Please choose additional languages to install 

? Besides JUnit and Jest, which testing frameworks would you like to use? 

? Would you like to install other generators from the JHipster Marketplace? Yes

? Which other modules would you like to use? 

Installing languages: en

***
At the end of the installation you may be given some warning messages. So then you have to install them and start the installation process again.

`sudo npm install packagename@version`

After successfull installation follwoing message will be displayed.
***
Application successfully committed to Git.

If you find JHipster useful consider sponsoring the project https://www.jhipster.tech/sponsors/

Server application generated successfully.

Run your Spring Boot application:
./mvnw

Client application generated successfully.

Start your Webpack development server with:
 npm start


> agent@0.0.0 cleanup /home/tharanga/Documents/INCUBATOR/egg-1/git/tt-center/AGENTS/Agent-pc
> rimraf target/{aot,www}

***
Now you should be able to run the project with intelijj idea.
So first of all you have to activate it's command line launcher.
This option is not available on Windows, otherwise you can find it in the Tools menu.

Tools | Create Command-line Launcher (available on Mac/Linux).

*Open Intelij idea IDE.

*Go to Tools -- > Generate Command line launcher

*Provide a path to create the launcher script

Then you an run applications with idea command.
`cd <folder you setup your applicaiton`

`idea pom.xml`

Then Intellij idea will be started with jhipster created files for the project.



`
* Model your entities with JDL Studio and download the resulting jhipster-jdl.jh file

https://start.jhipster.tech/jdl-studio/

* Generate your entities with 
`jhipster import-jdl jhipster-jdl.jh`

## Goal
Our goal is to generate for you a complete and modern Web app or microservice architecture, unifying:
* 
* A high-performance and robust Java stack on the server side with Spring Boot
* A sleek, modern, mobile-first front-end with Angular, React and Bootstrap
* A robust microservice architecture with the JHipster Registry, Netflix OSS, the Elastic Stack and Docker
* A powerful workflow to build your application with Yeoman, Webpack and Maven/Gradle

