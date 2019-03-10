## Architecture

This page describes in high level how huskyCI works and how the components work.

- **huskyCI API** (git `api` folder): is responsible for taking decisions and centralizing all security tests results data. API authenticates users using OpenID Connect and apps using local issued tokens (managed by API). API has all information about repos, clusters, organizations, security tests, outputs, inputs and how this entities are related.
- **huskyCI CLI Client** (git `cli` folder): is command line interface responsible for managing huskyCI activities such as adding repositories, add/editing/removing security tests, auth tokens, ignoring certain vulnerabilities checks and many more.
- **huskyCI UI Client** (git `ui` folder): is web interface that acts like a CLI interface using web browser.
- **huskyCI workers** (git `workers` folder): are responsible for interacting with huskyCI API and huskyCI Clusters to manage security tests. Use of workers are not mandatory, but is necessary when API can not connect directly on desired clusters.
- **huskyCI cluster**: is a group of systems that runs huskyCI security tests. Cluster can be a set of linux hosts with DockerAPI installed or a kubernetes cluster. 

## Architecture Draw

![Architecture Components](https://raw.githubusercontent.com/wiki/globocom/huskyci/images/architecture-components.png)
