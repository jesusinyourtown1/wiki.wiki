#### Stop / remove all Docker containers


```bash
docker stop $(docker ps -a -q)
docker rm $(docker ps -a -q)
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