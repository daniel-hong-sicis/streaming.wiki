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
## Open firewall
```
firewall-cmd --zone=public --permanent --add-port=8888/tcp
firewall-cmd --zone=public --permanent --add-port=5000-5050/udp
firewall-cmd --zone=public --permanent --add-port=49152-65535/udp
firewall-cmd --zone=public --permanent --add-port=8443/tcp

firewall-cmd --zone=public --permanent --add-port=80/tcp
firewall-cmd --zone=public --permanent --add-port=8080/tcp
firewall-cmd --zone=public --permanent --add-port=8180/tcp

firewall-cmd --reload
firewall-cmd --zone=public --list-all
```
## Download Docker Image & Run
```
sudo docker pull kurento/kurento-media-server:latest

docker run --rm \
    -p 8888:8888/tcp \
    -p 5000-5050:5000-5050/udp \
    -e KMS_MIN_PORT=5000 \
    -e KMS_MAX_PORT=5050 \
    kurento/kurento-media-server:latest

```



