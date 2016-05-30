# Intro 

### Docker Images 

```bash
docker pull python
```

```bash
docker images
```

Remove:
```bash
docker rmi python:2.7
```

Ports: 
```bash
docker run -d -p 5050:5000 training/webapp python app.py
```

The ‘-p 5050:5000’ maps the network port 5050 on the host to network port 5000 within the container.

Rename container:
```bash
docker rename jovial_pasteur conetix_test
```