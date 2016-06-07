### New Sandbox Environment for a Node

```bash
$ mkdir node
$ cd node
```

```bash
$ kitchen init --create-gemfile
$ bundle install
```

##### `.kitchen.yml` base version 

```yaml
---
driver:
  name: vagrant

provisioner:
  name: chef_solo

platforms:
  - name: centos65
    driver:
      box: learningchef/centos65
      box_url: learningchef/centos65

suites:
  - name: default
    run_list:
    attributes:
```

##### Create a box

```bash
kitchen create default-centos65
```