## How to run Zoomdata standalone server on Ubuntu
1.  Install Docker   
https://docs.docker.com/engine/installation/linux/ubuntulinux/
2.  Run: 
```bash
docker pull zoomdata/quickstart:latest

docker run -d -p 80:8080 --name zd-qs --sig-proxy=false zoomdata/quickstart:latest
``` 
> If 8080 already in use - kill processes on this port [how to](https://github.com/jesusinyourtown1/wiki/wiki/Docker) 

 
  Then:
```bash
docker exec -it Docker_container /bin/bash
``` 
3.Use the following command to access and open the limits.conf file:
```bash
vi /etc/security/limits.conf
```
> [How to edit & save read-only files in VIM](https://github.com/jesusinyourtown1/wiki/wiki/Docker) 

4.Add the following lines to the file:
```bash
zoomdata        soft    nproc           4096
zoomdata        hard    nproc           4096
zoomdata        soft    nofile          10000
zoomdata        hard    nofile          10000
```

5.Now open [this page](http://localhost/zoomdata)




-----------------------------------------------------------------
Tutorial on Zoomdata site: http://docs.zoomdata.com/docker-install