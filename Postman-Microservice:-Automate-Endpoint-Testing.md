Postman is a popular API client that makes it easy to create, share, test and document APIs. 

We have used it as a microservice to automate our API Endpoint testing, by writing test scripts using the Postman pm.test library. We have exported our collection and uploaded it as **Maven.postman_collection.json**.

To run the test scripts, first clone the repository, start up the docker engine, and run the command ```docker-compose up```.
Then to run the tests for the API endpoints, you can either:
1. Import it into the Postman client use the collection runner.

2. Download newman, a CLI for Postman.

    ```npm install -g newman```

    ```newman run Maven.postman_collection.json```

A test report should appear in the command line.


Postman fulfills the characteristics of a good microservice, as it is:
- Self-contained
- Lightweight
- Implementation-independent
- Independently deployable
- Business-oriented

Data consistency mechanisms are not needed.

Postman is called synchronously, although there is also support for asynchronous calls if needed.