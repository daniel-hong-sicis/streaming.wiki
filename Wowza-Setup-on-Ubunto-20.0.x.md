## Install Ubuntu

Download ISO Image (Ubuntu 20.04.3 LTS) from [Ubuntu Site](https://ubuntu.com/download/desktop).
And Run With the Minimal Install Option.

Setup ssh2 service
```
sudo apt install openssh-server
```

## Install Wowza Trial
```
Register email for trial.
Download Wowza setup file.
Receive the trial key from the registered email account.
And fill the reg-key in the input box.
Setup self-signed certificate.
```

## How to setup self-signed certificate
### Insall OpenSSL
Run update command to update package repositories
and install openssl
```
sudo apt-get update -y
sudo apt-get install -y openssl
```

### Create ROOT CA
Create Root CA's private key.
```
openssl genrsa -aes256 -out rootca_private.key 2048
```
Create Root CA's public key from the private key.
```
openssl rsa -in rootca_private.key -out rootca_public_key.pem -pubout
```



```

```

## Firewall Config for streaming service
```
TCP 1935        RTMP/RTMPE/RTMPT/RTSP-interleaved streaming/WOWZ™
TCP 8086-8088   Administration
UDP 6970-9999   RTP UDP streaming

TCP 443
TCP 554

```

```
sudo ufw allow 1935
sudo ufw allow 8086:8088/tcp
sudo ufw allow 6970:9999/udp

sudo ufw allow 443/tcp
sudo ufw allow 554/tcp
sudo ufw allow 554/udp

sudo ufw enable


```