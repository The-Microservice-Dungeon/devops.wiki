## Overview

This is a guide for you to implement a pipe on the basis of our examples. The goal is to execute unit tests and build a docker image that can then be doployed to the production environment.

## Java / Kotlin + Gradle

After learning about all the docker best practices, like alpine based images, multi stage builds and much more, we decided to just use the Gradle plugin [Jib](https://github.com/GoogleContainerTools/jib). So you will have to add this to your Gradle build file, you can find instructions [here](https://github.com/GoogleContainerTools/jib/tree/master/jib-gradle-plugin#setup)

WIP