## Open firewall
```
sudo ufw allow ssh
sudo ufw allow http
sudo ufw allow https
sudo ufw allow 1935/tcp
sudo ufw allow 5080/tcp
sudo ufw allow 5443/tcp
sudo ufw allow 5000:65000/udp
sudo ufw enable
```

## Download ant-media enterprise
```
- WebRTC 를 사용하려면 Enterprise Version 이 필요하다. 아님 직접 해당 부분을 개발사용하든지 해야한다.
- Community Version 은 HLS 만 사용 가능하다.
- RTMP Publish, HLS Viewing 도 가능하다.
```

## Admin Page
```
http://192.168.0.109:5080/
id: signal
pw: signal!@#$
```

## Restart networking service
```
sudo service networking restart
```

```


