### For OSX users:
* install [java 8](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)
* install [homebrew](http://brew.sh/)
* install gradle 1.8 ```brew install homebrew/versions/gradle18```
* download the code ```git clone https://github.com/flightstats/hub.git```
* build ```gradle build```

### Using IntelliJ:
* Download and install [IntelliJ](https://www.jetbrains.com/idea/download/)
* Start IntelliJ
* Checkout from version control - https://github.com/flightstats/hub
* Import gradle project using gradle 1.8 using ```/usr/local/Cellar/gradle18/1.8/libexec```
* Install the lombok plugin
* Enable annotation processing
* Run SingleHubMain with VM Options :
```
-Xmx2g -Xms2g -Dalert.run=false -Dapp.url=http://localhost:8080/
```
* install node - http://nodejs.org/download/
* cd src/test/integration/
* run install.sh
* create integration_config_local.js with 
```
hubDomain='localhost:9080';
integrationTestPath =  '';
```
* jasmine-node --captureExceptions --forceexit .

### Using DynamoDB Local

* [Download](http://docs.aws.amazon.com/amazondynamodb/latest/developerguide/Tools.DynamoDBLocal.html )
* Install it somewhere
* run ```java -Djava.library.path=./DynamoDBLocal_lib -jar DynamoDBLocal.jar -inMemory```
* create src/main/resources/default_local.properties with ```dynamo.endpoint=localhost:8000```

