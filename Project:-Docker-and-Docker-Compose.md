# Why

There needs to be an easy way to "evaluate" the UMA capabilities that are provided by the Resource Server. The current process requires environments to exist before the evaluation can begin. There are also a number of documented manual configurations that must be performed. We need to reduce / remove the "barrier to entry" for evaluation.

# How

A prescriptive process is need to simplify the obtaining an evaluation environment.  We assume the evaluator will have some developer and/or system administration skills.

## The process shall include:
* reuse existing services
* build project source code
* automate configuration
* manage environment lifecycle

# What

## Technology

### Containers

The technologies related to "containers" provide functionality that would enable the implementation.  Specifically, Docker "containers" will be used to provide the means to deliver the services required for the solution.  Where possible, existing Docker containers from Docker Hub, shall be used for reusable services.  For other services, custom Docker containers will need to be created.

### Orchestration

All of the containers needs to be properly managed as part of the lifecycle.  An "orchestration" mechanism would assist in managing the lifecycle.  There are two options for orchestration:

* Docker Compose
* Kubernetes

This project is focused on making it easy to "try" the UMA solution.  Docker Compose is a lite-weight orchestration mechanism that is typically installed with Docker.  Kubernetes is "Production Grade" orchestration mechanism that is heavier-weight and would require an extra technology installation by the evaluator.  Kubernetes is focused on supporting production operations with capabilities like auto scaling and recovery.  We will be using Docker Compose for the initial delivery of this project.  We will consider including a solution using Kubernetes in an update.


