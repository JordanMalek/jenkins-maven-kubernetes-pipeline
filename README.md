# Jenkins Pipeline for Java Application using Maven, SonarQube, Argo CD, Helm, and Kubernetes

![Pipeline Screenshot](https://user-images.githubusercontent.com/43399466/228301952-abc02ca2-9942-4a67-8293-f76647b6f9d8.png)

This guide provides step-by-step instructions to set up an end-to-end Jenkins pipeline for a Java application, integrating SonarQube, Argo CD, Helm, and Kubernetes.

## Prerequisites

* Java application code hosted on a Git repository
* Jenkins server
* Kubernetes cluster
* Helm package manager
* Argo CD

## Steps

### 1. Install Required Jenkins Plugins

* Git plugin
* Maven Integration plugin
* Pipeline plugin
* Kubernetes Continuous Deploy plugin

### 2. Create a Jenkins Pipeline

* Create a new pipeline job in Jenkins and configure it with the Git repository URL.
* Add a `Jenkinsfile` to the repository to define the pipeline stages.

### 3. Define Pipeline Stages

1. Checkout source code from Git
2. Build the Java application using Maven
3. Run unit tests with JUnit and Mockito
4. Perform code quality analysis with SonarQube
5. Package the application into a JAR file
6. Deploy to a test environment using Helm
7. Run user acceptance tests (e.g., Selenium)
8. Promote to production using Argo CD

### 4. Configure Pipeline Stages in Jenkins

* **Stage 1:** Use Git plugin for source code checkout
* **Stage 2:** Use Maven Integration plugin for building
* **Stage 3:** Use JUnit and Mockito for testing
* **Stage 4:** Use SonarQube plugin for code analysis
* **Stage 5:** Package into a JAR with Maven
* **Stage 6:** Deploy with Helm via Kubernetes Continuous Deploy plugin
* **Stage 7:** Run UAT with a testing framework
* **Stage 8:** Promote with Argo CD

### 5. Set Up Argo CD

* Install Argo CD on the Kubernetes cluster
* Set up a Git repository for Helm charts and manifests
* Create a Helm chart for the Java application
* Add the chart to the Git repository tracked by Argo CD

### 6. Integrate Jenkins with Argo CD

* Add Argo CD API token to Jenkins credentials
* Update the pipeline to include Argo CD deployment stage

### 7. Run the Pipeline

* Trigger the Jenkins pipeline
* Monitor all stages and resolve any issues