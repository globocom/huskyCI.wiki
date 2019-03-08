## Organization

An organization is a group of people that makes use of huskyCI. All other entities are associated with an organization.
* URL - Used by huskyCI to communicate with the API
* Name - Organization name
* Authentication Type - Open ID Connect (for now)
* Authentication Parameters - May vary with each authentication type

## Clusters

A cluster is a group of systems that runs huskyCI's security tests.
* Name - Cluster name
* Authentication Type - Certificate (for now)
* Authentication Parameters - May vary with each authentication type
* Endpoints - Each host's IP address and port with Docker API
* Organization

## Security Tests

Settings made to verify vulnerabilities
* Name - Security Test Name
* Languages - Programming languages supported by the security tests
* Dockerfile - File with all the settings needed to run a security test
* Organization
* Parser - Receives the output from a security test and standardizes it

## Output

How an user is notified of the security vulnerabilities found 


## Tokens

Used to guarantee runner authenticity (gitlab)

## Repository

Code repositories that will be analyzed
All other data types are associated with a repository

## Ignore

Possibility to add a comment string to make huskyCI ignore a vulnerability result or vulnerable line

## Inputs

Different ways of getting in touch with the API to signal a new analysis needs to be made

