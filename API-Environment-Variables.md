# Environment variables

#### Logging:

* **HUSKYCI_GRAYLOG_ADDR** or **GELF_GRAYLOG_SERVER**: Address for graylog server (example: 192.0.2.10:12001)
* **HUSKYCI_GRAYLOG_PROTO**: Protocol used to send events to graylog (`tcp` or `udp`)
* **HUSKYCI_APP_NAME** or **GELF_APP_NAME**: App name used for logging
* **HUSKYCI_TAGS** or **GELF_TAGS**: Tags sent on GELF
* **HUSKYCI_DEV**: When this env-var is true, log is printed at stdout and not sent to graylog server(default is true)

#### Database:

* **MONGO_HOST**: Host to API connect
* **MONGO_PORT**: Database port (default 27017)
* **MONGO_TIMEOUT**: Database connection timeout (default 60s)
* **MONGO_DATABASE_NAME**: Database name
* **MONGO_DATABASE_USERNAME**: Username used to authenticate at database
* **MONGO_DATABASE_PASSWORD**: Password used to authenticate at database

#### Cluster:

* **DOCKER_HOST**: Main Docker API host address (temp configuration)
* **DOCKER_HOSTS_LIST**: Comma-separated list of hosts with docker API exposed to huskCI API
* **DOCKER_API_PORT**: Port used to connect to API at docker hosts (default 2376)
* **DOCKER_HOSTS_CERT**: Path to certificate file (default: cert.pem)
* **DOCKER_HOSTS_KEY**: Path to private key associated to certificate (default: key.pem)
* **DOCKER_CERT_PATH**: Path with certificates
* **DOCKER_TLS_VERIFY**: Boolean to verify TLS certificates at docker hosts

#### Running:

* **HUSKY_API_PORT**: App port used to listen requests (default 9999)
* **HUSKY_API_ENABLE_HTTPS**: Bool to initiate huskyCI API using TLS (default true)

#### Repositories: 

* **GIT_PRIVATE_SSH_KEY**: Private key used to clone authenticated git repositories

#### Client:

* **HUSKYCI_REPO_URL** : Repository to be checked - If GIT_PRIVATE_SSH_KEY is set, use `git@github.com:globocom/huskyci.git`, otherwise: `https://github.com/globocom/huskyci.git` 
* **HUSKYCI_GRAYLOG_PROTO**: Protocol used to send events to graylog (`tcp` or `udp`)
* **HUSKYCI_APP_NAME** or **GELF_APP_NAME**: App name used for logging
* **HUSKYCI_TAGS** or **GELF_TAGS**: Tags sent on GELF
* **HUSKYCI_DEV**: When this env-var is true, log is printed at stdout and not sent to graylog server(default is true)
