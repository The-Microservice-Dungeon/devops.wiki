## Overview

The basis of our microservice architecture is the event streaming service [Apache Kafka](https://kafka.apache.org/). The fundamental idea is, that every service publishes events to a specific topic, in our case probably one for each service. Other services can then subscribe to these topics and consume published events. For example, the robot service publishes events, like the spawn of a new robot, to a topic called robot and another service might consume it to update its own database. However the implementation varies by programming language. If you want to read more about the workings of Kafka, here is a link to the [Official Documentation](https://kafka.apache.org/documentation/)


## Production Environment

In our production environment, kafka will be deployed as a docker container with an open port for communication. Regardless of the language, you will have to provide your implementation with an address to connect to the kafka broker. For that matter, it is important you use our specified [environment variables](https://github.com/The-Microservice-Dungeon/devops/wiki/Environment-Variables), because the address of the broker might change in future server implementations and most likely differs from your local environment.

## Local development

For developing purposes, we provide a docker compose file in our [kafka branch](https://github.com/The-Microservice-Dungeon/devops/tree/kafka). Follow the instructions to spin up a working kafka broker on your local machine. This can be used to test the creation of topics and other kafka operations.

***Important:*** Do not use this for unit / integration tests, as there won't be a kafka broker in your pipeline. At least that is the current state, if mocking events _really_ is'nt enough, please let us know and we might reconsider this decision.