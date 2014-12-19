The Hub uses gradle, and does not yet work with Gradle 2.0.  We've been using gradle 1.8
For OSX users:
* install [java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* install [homebrew](http://brew.sh/)
* install gradle 1.8 ```brew install homebrew/versions/gradle18```
* download the code ```git clone https://github.com/flightstats/hubv2.git```
* build ```gradle build```

Using IntelliJ:
* Download and install [IntelliJ](https://www.jetbrains.com/idea/download/)
* Start IntelliJ
* Checkout hubv2 from github
* Import gradle project using gradle 1.8 using ```/usr/local/Cellar/gradle18/1.8/libexec```
* Install the lombok plugin
* Enable annotation processing
* Run HubMain with the program argument 'useDefault'
* install node - http://nodejs.org/download/
* cd src/test/integration/
* run install.sh
* create integration_config_local.js with 
```
hubDomain='localhost:9080';
integrationTestPath =  '';
```
* jasmine-node --captureExceptions --forceexit .