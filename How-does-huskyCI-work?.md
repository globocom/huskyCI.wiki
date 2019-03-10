# How does it work?

Imagine that an organization has projects like `awesome-golang-project`, `awesome-python-project` and `awesome-ruby-project`. In each project's CI configuration file, the following example code may be included:

```
test-project:
  stage: huskyCI
  script:
    - wget urlTo.huskyCI/huskyci-client
    - chmod +x huskyci-client
    - ./huskyci-client
```

By adding this simple stage, requests will be made to huskyCI API and it will start analyzing new code submitted via Pull Request using well-known open source static analysis tools, as shown in the example bellow:

![architecture](https://raw.githubusercontent.com/wiki/globocom/huskyci/images/arch-example-huskyCI.png)

## What is this huskyCI Client all about?

Well, actually [huskyCI Client][huskyCI Client] is just a binary built in Golang that performs the proper requests to huskyCI API, waits security tests finish and inteprets the results by returning errors (if vulnerabilities are found) or not:

```
$ ./huskyci-client

[HUSKYCI][*] new-feature-branch -> https://url.to.repository/team/project.git
[HUSKYCI][*] HuskyCI analysis started! UUT3MoVnLio9r5syzhbOIZYdLqbx4EDT

[HUSKYCI][!] Severity: MEDIUM
[HUSKYCI][!] Confidence: HIGH
[HUSKYCI][!] Details: Potential file inclusion via variable
[HUSKYCI][!] File: /go/src/code/example/example/example.go
[HUSKYCI][!] Line: 76
[HUSKYCI][!] Code: os.Open(path)

[HUSKYCI][!] Severity: LOW
[HUSKYCI][!] Confidence: HIGH
[HUSKYCI][!] Details: Errors unhandled.
[HUSKYCI][!] File: /go/src/code/example2/example2/example2.go
[HUSKYCI][!] Line: 132
[HUSKYCI][!] Code: subdirs, _ := ioutil.ReadDir(p)

[HUSKYCI][X] :(
exit status 1
```

#### Starting a new analysis:

Use the following curl command to manually start a new analysis:

```
curl -s -H "Content-Type: application/json" -d '{"repositoryURL":"https://github.com/tsuru/cst.git","repositoryBranch":"master"}' http://localhost:8888/husky
```

Result:

```
{"RID":"8L85jTJgtuN7o7pRi3sUQ3R4KuCjRcP9","details":"Request received.","result":"ok"}
```

#### Checking analysis status:

Use the following curl command now to manually check the results of the analysis:

```
curl -s localhost:8888/husky/8L85jTJgtuN7o7pRi3sUQ3R4KuCjRcP9