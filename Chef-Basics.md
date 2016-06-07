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

##### Login: 

```bash
kitchen login machine_name
```
##### Setup:
```bash
kitchen setup machine_name
```
##### List:
```bash
kitchen list
```
> Provisioner is a generic term for any kind of configuration management software

Chef Client can operate in one of three modes:

- Local mode
- Client mode
- Solo mode