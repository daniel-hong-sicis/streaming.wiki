## Install Ubuntu

Download ISO Image (Ubuntu 20.04.3 LTS) from [Ubuntu Site](https://ubuntu.com/download/desktop).
And Run With the Minimal Install Option.

```
```

## Install Wowza Trial
```
Register email for trial.
Download Wowza setup file.
Receive the trial key from the registered email account.
And fill int the reg-key input box with the trial key.
Setup self-signed certificate.
```

## How to setup self-signed certificate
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