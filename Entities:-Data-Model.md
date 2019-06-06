## Organization

An organization is a group of people that makes use of huskyCI. HuskyCI organizations can be used to organize assets like clusters, repos and others entities to provide a separation of duties, also each organization can have a different authentication type.

The params of a organization are:
* **URL** - Used by huskyCI to communicate with the API
* **Name** - Organization name
* **Authentication Type** - Open ID Connect (for now)
* **Authentication Parameters** - May vary with each authentication type

## Clusters

A cluster is a group of systems that runs huskyCI's security tests (batch jobs). Clusters can be a set of hosts running Docker with API exposed to huskyCI API or a kubernetes cluster.

The params of a cluster are:
* **Name** - Cluster name
* **Authentication Type** - Certificate (for now)
* **Authentication Parameters** - May vary with each authentication type
* **Endpoints** - Each host's IP address and port with Docker API
* **Organization**

## Repository

Code repositories is principal struct at huskyCI (all other data types can be associated with a repository). Repositories represents where code resides to be analysed by security tests. 

The params of a repository are:
* **Name** - Repo name
* **Authentication Type** - None/Token/PublicKey
* **Authentication Parameters** - May vary with each authentication type
* **URL** - Clone URL associated with repo and authentication type
* **Organization**

## Security Tests

Security tests are batch jobs that verify source code on code repository to find vulnerabilities. Each security test is a Dockerfile or Docker Image with required tools to run static/dynamic analysis on source code.

The params of a security test are:
* **Name** - Security Test Name
* **Languages** - Programming languages supported by the security test
* **Type** - Type of security test (Dockerfile/DockerImage)
* **Dockerfile** - File with all the settings needed to run a security test
* **DockerImage** - Docker image with all requirements needed to run a security test
* **Organization**
* **Parser** - Script receives the output from a security test and standardizes it

## Output

Output is how an user (commit author) is notified about the security vulnerabilities found at security tests executed on determined code repository.

The params of a output are:
* **Name** - Output Name
* **Security Reviewer** - List of emails that be notified always
* **Type** - Type of output (slack bot/email/ticket/github pull request bot)
* **Type params** - May vary with each output type
* **Organization**
* **Parser** - Script receives the output from a parsed security test and transform them to output notify user

## Tokens

Tokens are a authentication method issued to enable huskyCI authentication at standalone runners like Gitlab CI Runnners. Tokens can be associated with code repositories or with entire organization (useful for using organization shared runners).

The params of a token are:
* **Name** - Token Name
* **Notification** - List of emails that be notified when token is expiring
* **Value** - Value of token
* **Validity** - Validity of token
* **Organization**
* **Repository**

## Ignore

Ignore lists have a possibility to add list of fields to detect and ignore a false positive vulnerability.

The params of a ignore list are:
* **Name** - Token Name
* **Params** - Fields and values used to determine if a vulnerability detected is a false positive
* **Organization**
* **Repository**

## Inputs

Inputs are different ways of getting in touch with the API to signal a new analysis needs to be made. Examples of input are webhooks that call API using specific header authentication.

The params of a input are:
* **Name** - Input Name
* **Type** -  Type of output (WebHook for now)
* **Type Params** -  Set of configurations to each type of input. For webhook, params are **Authentication header** (`X-Gitlab-Token` or `X-Hub-Signature`), **Authentication algorithm** (`HMACSHA1` or `None`) and **secret**.
* **Organization Auto Create** - Boolean that autoregister repositories for entire organization
* **Organization**
* **Repository**

