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
TBD..
```

