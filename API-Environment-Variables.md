# Complete List

#### Logging:

| Name | Description | Example(s) | Required | Default |
| --- | --- | --- | --- | --- |
| HUSKYCI_LOGGING_GRAYLOG_ADDR | Graylog server address | `10.10.10.11:12001` | no | |
| HUSKYCI_LOGGING_GRAYLOG_PROTO | Protocol used to send events to graylog | `tcp` or `udp` | no | |
| HUSKYCI_LOGGING_GRAYLOG_APP_NAME | App name used for logging | `huskyCI` | no | |
| HUSKYCI_LOGGING_GRAYLOG_TAG | Tag to be sent on GLEF | `huskyCI` | no | |
| HUSKYCI_LOGGING_GRAYLOG_DEV | If set to true, log is printed to STDOUT and not sent to Graylog | `true` or `false` | no | `true` |

#### Database:

| Name | Description | Example(s) | Required | Default
| --- | --- | --- | --- | --- |
| **HUSKYCI_DATABASE_MONGO_ADDR** | MongoDB server address | `10.10.10.12` | yes | |
| **HUSKYCI_DATABASE_MONGO_DBNAME** | MongoDB database name | `huskyCI-DB-123` | yes | |
| **HUSKYCI_DATABASE_MONGO_DBUSERNAME** | MongoDB database username | `huskyCI-User-123` | yes | |
| **HUSKYCI_DATABASE_MONGO_DBPASSWORD** | MongoDB database password | `1w1lln0tU53th15p455w0rd` | yes | |
| HUSKYCI_DATABASE_MONGO_PORT | MongoDB port used | `3001` | no | `27017` |
| HUSKYCI_DATABASE_MONGO_TIMEOUT | MongoDB connection timeout | `120` | no | `60` |
| HUSKYCI_DATABASE_MONGO_POOL_LIMIT | MongoDB pool limit | `300` | no | `1000` |

#### Docker API:

| Name | Description | Example(s) | Required | Default
| --- | --- | --- | --- | --- |
| **HUSKYCI_DOCKERAPI_ADDR** | Docker API host address | `10.10.10.13` | yes | |
| **HUSKYCI_DOCKERAPI_CERT_PATH** | Path which contains certificates generated | `/go/src/github.com/globocom/huskyCI/` | yes | |
| **HUSKYCI_DOCKERAPI_CERT_FILE** | Path which contains the certificate file | `/go/src/github.com/globocom/huskyCI/cert.pem` | yes | |
| **HUSKYCI_DOCKERAPI_CERT_KEY** | Path which contains the private key associated to certificate | `/go/src/github.com/globocom/huskyCI/key.pem` | yes | |
| **HUSKYCI_DOCKERAPI_CERT_CA** | Path which contains the CA file | `/go/src/github.com/globocom/huskyCI/ca.pem` | no | |
| HUSKYCI_DOCKERAPI_CERT_FILE_VALUE | Content of `cert.pem` certificate. To be used when deploying without the need to pass `cert.pem` as part of the command. | `-----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----` | no | |
| HUSKYCI_DOCKERAPI_CERT_KEY_VALUE | Content of `key.pem` key. To be used when deploying without the need to pass `key.pem` as part of the command. | `-----BEGIN RSA PRIVATE KEY----- ... -----END RSA PRIVATE KEY-----` | no | |
| HUSKYCI_DOCKERAPI_API_TLS_CERT_VALUE | Content of `api-tls-cert.pem` certificate. To be used when deploying without the need to pass `api-tls-cert.pem` as part of the command. | `-----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----` | no | |
| HUSKYCI_DOCKERAPI_API_TLS_KEY_VALUE | Content of `api-tls-key.pem` key. To be used when deploying without the need to pass `api-tls-key.pem` as part of the command. | `-----BEGIN PRIVATE KEY----- ... -----END PRIVATE KEY-----` | no | |
| HUSKYCI_DOCKERAPI_CERT_CA_VALUE | Content of `ca.pem` certificate. To be used when deploying without the need to pass `ca.pem` as part of the command. | `-----BEGIN CERTIFICATE----- ... -----END CERTIFICATE-----` | no | |
| HUSKYCI_DOCKERAPI_PORT | Docker API port | `3003` | no | `2376` |
| HUSKYCI_DOCKERAPI_TLS_VERIFY | Boolean to verify TLS certificates at Docker API host | `false` | no | `false` |

#### huskyCI API:

| Name | Description | Example(s) | Required | Default
| --- | --- | --- | --- | --- |
| HUSKYCI_API_PORT | App port used to listen requests | `3001` | no | `8888` |
| HUSKYCI_API_ENABLE_HTTPS | Bool to initiate huskyCI API using TLS | `true` or `false` | no | `false` |
| HUSKYCI_API_GIT_PRIVATE_SSH_KEY | Private key used to clone authenticated git repositories | `----BEGIN RSA PRIVATE KEY----- ....` | no |  |

#### huskyCI Client (to be set inside CI container):

| Name | Description | Example(s) | Required | Default
| --- | --- | --- | --- | --- |
| **HUSKYCI_CLIENT_API_ADDR** | huskyCI API address | `http://10.10.10.14` | yes | |
| **HUSKYCI_CLIENT_REPO_URL** | Repository to be checked | `git@github.com:globocom/huskyci.git` (if HUSKYCI_API_GIT_PRIVATE_SSH_KEY enabled) or `https://github.com/globocom/huskyci.git` otherwise | yes | |
| **HUSKYCI_CLIENT_REPO_BRANCH** | Check current branch to be checked | `$CI_COMMIT_REF_NAME` (gitlabCI) | yes | |
| **HUSKYCI_CLIENT_API_USE_HTTPS** | Set this boolean if huskyCI is using TLS | `true` or `false` | no | false |
| **HUSKYCI_CLIENT_NPM_DEP_URL** | URL for other NPM dependencies libraries | https://artifactory.myorg.com/artifactory/api/npm/npm-repos| no | |