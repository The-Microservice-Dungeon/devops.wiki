## Overview

This section is an explanation on how we implemented the build pipelines and what they are supposed to do.
We are only covering Java & Kotlin, because the map service team provided their own pipe (Thank you <3). Everything is done with github actions, so if you want to understand how this works in greater detail, please read the [Github Actions Documentation](https://docs.github.com/en/actions/learn-github-actions) (like: what is a job? when will this run? etc.)

You can find a specific implementation [here](https://github.com/The-Microservice-Dungeon/gamelog/blob/main/.github/workflows/Full%20Pipe.yml).

## Testing

Thankfully, all of the Java/Kotlin repositories run on maven/gradle which make testing pretty straight forward. The goal is to execute either `maven test` or `gradle test` respectively. In order to do that, we have to make some preparations:

### Setup a database

Some services do need a db, either because the service would crash otherwise, or because they are actively using it in their tests. The db setup is done via the `services` block. There we can define containers that should startup before the steps are executed. For mysql we use our favority version of the mysql image on docker hub. Also we need to define some environment variables for the db to start, like a username and password, which can be done in the `env` block. Furthermore, adding a healthcheck (mysqladmin ping) seems reasonable, to ensure the db is ready to accept connections when we need it to.

### Get the source code

This is a one liner: use the default action `actions/checkout@v2`

### Install a JDK

This is also done using an action: `actions/setup-java@v2` which takes a couple of arguments:

- `java-version` e.g. 8, 11 etc.
- `distribution` there are a couple of options, but it is recommended to use temurin as adoptopenjdk apparently lacks further support.
- `cache` a very important and easy option to configure either maven or gradle caches. Maven works pretty flawless out of the box, gradle however, needs a bit more configuration and also doesnt work as well

### (Semi-optional) Configure surefire plugin

If you want to exclude tests from running, you have to configure surefire in your local environment first or use command line parameters. Lookup maven or gradle commands for that.



## Building a docker image

The goal is to have a runnable docker image on the [github container registry](https://docs.github.com/en/packages/learn-github-packages/introduction-to-github-packages) ghcr.io for the production server to pull and run.

First of all, we need to login to the github container registry, you can do that with the `docker/login-action@v1` (providing ghcr.io as the registry and passing github actor + token)

**Building the actual image**

For this we use [jib](https://github.com/GoogleContainerTools/jib), a really nice plugin to containerize java applications. It's really smart and can drastically reduce build times and you can configure it easily in the command line or your local project. We are using a slightly modified version of the quickstart command:

```yml
mvn compile com.google.cloud.tools:jib-maven-plugin:3.1.4:build 
-Djib.to.image=ghcr.io/the-microservice-dungeon/$REPOSITORY_NAME/$IMAGE_NAME 
-Djib.from.image=eclipse-temurin:17-alpine
```

This builds the image to the url provided via the `-Djib.to.image=` flag, based on a java 17 development kit and the [alpine linux](https://alpinelinux.org/about/) distribution.

If you want to know more about jib, or modify your docker image in any way, this is the place to do it. Read their [Github documentation](https://github.com/GoogleContainerTools/jib#readme) if you want to know more (use links to either their maven or gradle plugin).