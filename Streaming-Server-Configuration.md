# Linux Setup
## Create user

```
adduser sicis
passwd sicis
usermod –aG wheel sicis
```

## Install yum / Docker
```
yum install -y yum-utils

yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

yum install docker-ce docker-ce-cli containerd.io

systemctl start docker
```

### Test Docker
```
docker run hello-world
```

# Kurento Setup
```
sudo docker pull kurento/kurento-media-server:latest

docker run -d --name kms --network host kurento/kurento-media-server:latest

[Logging]
docker logs --follow kms >"kms-$(date '+%Y%m%dT%H%M%S').log" 2>&1
```



