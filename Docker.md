#### Stop / remove all Docker containers


```bash
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
```

##### Remove all untagged images:
```bash
docker rmi $(docker images | grep "^<none>" | awk "{print $3}")
```



#### Specify port: 
```bash
docker run -p 8080:8080 -td test02
```

#### List of  all containers
- To show only running containers use: 
```bash
docker ps
```  

- To show all containers use: 
```bash
docker ps -a
```  

## Other

#### Freeing up a TCP/IP port

```bash
sudo fuser -k PORT_HERE/tcp
```  

#### VI (VIM) Editor

- How to copy paste contents in VI editor?
http://askubuntu.com/questions/256782/how-to-copy-paste-contents-in-vi-editor

- Saving a read-only file edited in vi / vim
http://www.geekyboy.com/archives/629


```bash
:w!
``` 
then
```bash
:w ! sudo tee %
``` 

#### Run long bash script with sudo 
```bash
sudo /bin/bash -c "YOUR_LONG_COMMAND_HERE"
```