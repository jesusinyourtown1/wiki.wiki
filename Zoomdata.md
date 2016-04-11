## How to run Zoomdata standalone server on Ubuntu
1.  Install Docker   
https://docs.docker.com/engine/installation/linux/ubuntulinux/
2.  Run: 
```bash
docker pull zoomdata/quickstart:latest

docker run -d -p 80:8080 --name zd-qs --sig-proxy=false zoomdata/quickstart:latest
``` 
> If 8080 already in use - kill processes on this port [HowTo here](/Docker) 

 
  Then:
```bash
docker exec -it Docker_container /bin/bash
``` 
3. Use the following command to access and open the limits.conf file:
```bash
vi /etc/security/limits.conf
```
