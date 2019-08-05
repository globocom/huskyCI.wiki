## MongoDB 

Set up a MongoDB using your desired OS/configuration (preferably secure 🐼).

## huskyCI Docker API (CentOS instructions)

#### Install docker API:

Install `docker-engine`:
```sh
yum install docker-engine
```
Create a docker servide folder:
```sh
mkdir /etc/systemd/system/docker.service.d
```
Set these configuration into override.conf:
```sh
vim /etc/systemd/system/docker.service.d/override.conf
```
Add this content:
```
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd -H fd:// -H tcp://0.0.0.0:2376
```
Reload daemon:
```sh 
systemctl daemon-reload
```
Restart docker:
```sh
systemctl restart docker.service
```
Test docker API locally:
```sh
curl localhost:2376/v1.24/version
```
---
#### Securing your Docker API (recommended 🐼):

Create certificates folder:
```
mkdir /data/certs && cd /data/certs
```
Download `create-certs.sh` script from huskyCI:
```sh
wget https://raw.githubusercontent.com/globocom/huskyCI/master/deployments/scripts/create-certs.sh
```
Set environment variable for certificates information:
```
echo 'export CERT_PASSPHRASE="mypassword$RANDOM"' > .env
echo 'export CERT_DOCKER_API_HOST="address.to.dockerapi.host"' >> .env
echo 'export CERT_HUSKYCI_HOST="address.to.huskyci.host"' >> .env
```
```
. .env
```

Create CA certificate: 
```sh
./create-certs.sh -m ca -pw $CERT_PASSPHRASE -t . -e 900
```
Create docker API server certificate:
```
./create-certs.sh -m server -h $CERT_DOCKER_API_HOST -pw $CERT_PASSPHRASE -t . -e 365
```
Create docker API client certificate:
```
./create-certs.sh -m client -h $CERT_HUSKYCI_HOST -pw $CERT_PASSPHRASE -t . -e 365
```
Update override.conf configuration:
```
vim /etc/systemd/system/docker.service.d/override.conf
```
Add this new content:
```
[Service]
ExecStart=
ExecStart=/usr/bin/dockerd --tlsverify --tlscacert=/data/certs/ca.pem --tlscert=/data/certs/server-cert.pem --tlskey=/data/certs/server-key.pem -H fd:// -H tcp://0.0.0.0:2376
```
Reload daemon:
```
systemctl daemon-reload
```
Restart docker:
```
systemctl restart docker.service
```
Test secure docker API locally:
```sh
curl -k https://localhost:2376/v1.24/version --cert /data/certs/client-cert.pem --key /data/certs/client-key.pem --cacert /data/certs/ca.pem
```
You need now to save `ca.pem`, `client-key.pem` and `client-cert.pem` to be used in huskyCI host so it can connects to docker API securely! 🔒

#### Pulling images
After setting up huskyCI Docker API, you can pull [huskyCI images](https://hub.docker.com/u/huskyci) into this host or let huskyCI do this automatically when receiving first requests (may take some time). If you prefer the first strategy, use the following commands:
```
docker pull huskyci/enry
```
```
docker pull huskyci/bandit
```
```
docker pull huskyci/safety
```
```
docker pull huskyci/brakeman
```
```
docker pull huskyci/gosec
```
```
docker pull huskyci/retirejs
```
```
docker pull huskyci/npmaudit
```

## huskyCI API ([tsuru](https://github.com/tsuru/tsuru) PaaS instructions)

Go to huskyCI folder:
```
cd $GOPATH/src/github.com/globocom/huskyCI
```
Copy certificates generated into `api` folder:
```
cp $MYCERTFOLDER/{ca.pem,client-key.pem,client-cert.pem} api/
```
Rename `client-key.pem` and `client-cert.pem` so huskyCI can read the right files when deploying: 
```
mv client-key.pem key.pem
```
```
mv client-cert.pem cert.pem
```
Build huskyCI:
```
make build
```
Create a new Tsuru app:
```
tsuru app-create huskyCI go 
```
Set all environment variables needed ([complete list](https://github.com/globocom/huskyci/wiki/API-Environment-Variables)):
```
tsuru env-set MONGO_HOST=urlto.mongo.com -p
```

If you want huskyCI to use HTTPS, generate `api-tls-cert.pem` and `api-tls-key.pem` before deploying. Also, you should set `HUSKY_API_ENABLE_HTTPS` environment variable to `true`. 

If you've decided to use the Docker API secure method mentioned above, you need to set these environment variables with the commands below:
```
tsuru env-set -p -a <my-app's-name> HUSKYCI_DOCKERAPI_CERT_FILE_VALUE="$(cat /path/to/my/file)"
tsuru env-set -p -a <my-app's-name> HUSKYCI_DOCKERAPI_CERT_KEY_VALUE ="$(cat /path/to/my/file)"
tsuru env-set -p -a <my-app's-name> HUSKYCI_DOCKERAPI_CERT_CA_VALUE ="$(cat /path/to/my/file)"
```

Deploy huskyCI in tsuru (HTTP):
```
tsuru app-deploy -a huskyCI api/huskyci api/config.yaml Procfile
```

Deploy huskyCI in Tsuru (HTTPS enabled):
```
tsuru env-set -p -a <my-app's-name> HUSKYCI_DOCKERAPI_API_TLS_CERT_VALUE ="$(cat /path/to/my/file)"
tsuru env-set -p -a <my-app's-name> HUSKYCI_DOCKERAPI_API_TLS_KEY_VALUE ="$(cat /path/to/my/file)"
tsuru app-deploy -a huskyCI api/huskyci api/config.yaml Procfile
```

## huskyCI Client ([tsuru](https://github.com/tsuru/tsuru) PaaS instructions)

Build client locally (Linux binary): 
```sh
make build-client-linux
```
Create a static Tsuru app: 
```sh
tsuru app-create huskyCI-client static 
```
Deploy huskyCI client in Tsuru:
```sh
tsuru app-deploy -a huskyCI-client huskyci-client
```

## Developer's CI

Ask kindly 🐼 your development team to add a new stage into their project's CI (`.gitlab-ci.yml` example):
```yml

stages:
  - huskyCI

huskyCI:
    stage: huskyCI
    variables:
        HUSKYCI_CLIENT_URL: http://urlto.huskyci-client
        HUSKYCI_CLIENT_API_ADDR: http://urlto.huskyci-API
        HUSKYCI_CLIENT_REPO_URL: gitlab@gitlab.YOURORG.com:$CI_PROJECT_PATH.git
        HUSKYCI_CLIENT_REPO_BRANCH: $CI_COMMIT_REF_NAME
        HUSKYCI_CLIENT_API_USE_HTTPS: "false"
    script:
        - wget $HUSKYCI_CLIENT_URL/huskyci-client
        - chmod +x huskyci-client
        - ./huskyci-client
``` 