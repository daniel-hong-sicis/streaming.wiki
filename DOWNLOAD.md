[rtp-receiver.zip](https://github.com/daniel-hong-sicis/streaming/files/7051200/rtp-receiver.zip)


ffmpeg -re -i videos\3M_CH1A.h264 -an -c:v copy -f rtp -sdp_file 3M_CH1A.udp.sdp "udp://211.238.157.144:5004" -t 10


ffmpeg -re -i videos\Text720p.mp4 -an -c:v copy -f mpegts "udp://211.238.157.144:5005"
ffplay -i mpegts udp://211.238.157.144:5005

ffmpeg -re -i videos\Text720p.mp4 -an -c:v copy -f mpegts udp://211.238.157.144:5005
ffplay -f mpegts -i udp://211.238.157.144:5005


ffmpeg -re -i sample1.mp4 -an -c:v copy -f mpegts udp://211.238.157.144:5005


ffmpeg -re -i TextInMotion-VideoSample-720p.mp4 -an -c:v copy -f mpegts udp://211.238.157.144:5005
ffplay -f mpegts -i udp://211.238.157.144:5005