## Install Ubuntu

Download ISO Image (Ubuntu 20.04.3 LTS) from [Ubuntu Site](https://ubuntu.com/download/desktop).
And Run With the Minimal Install Option.

```
```

## Firewall Config
```
TCP 1935 RTMP/RTMPE/RTMPT/RTSP-interleaved streaming/WOWZ™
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