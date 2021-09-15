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

## Restart networking service
```
sudo service networking restart
```


## Admin Page
```
http://192.168.0.109:5080/
id: signal
pw: signal!@#$
```
## Register RTMP Source
```
1 Go to Admin Page -> Left Menu -> Application -> LiveApp.
2 Right Page -> New Live Stream --> Stream Source Click.
3 Name field : stream1
4 Stream URL : rtmp://192.168.0.109/stream1 (default rtmp port == 1935)
5 keep blank field "Stream Id" --> will be generated.
6 Click create button.
7 Check auto generated Stream Id from LiveApp list.
```
<img width="633" alt="chrome_yGxqKuIDxg" src="https://user-images.githubusercontent.com/89110615/133349007-7fbcb8e7-e5de-4db1-91a8-7dde6b3f7a54.png">


## Video Source (TEST) : with ffmpeg
```
ffmpeg -re -i D:\VIDEOTEST\500K\stream1.avi -an -c:v copy -f flv \
       rtmp://192.168.0.109/LiveApp/816310254237109345947321
```

## Receive Video with WebRTC
```
1 Execute Internet Browser.
2 Open the fallowing url
   http://192.168.0.109:5080/LiveApp/play.html?name=816310254237109345947321

```
