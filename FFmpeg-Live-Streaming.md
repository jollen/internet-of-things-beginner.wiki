## Mac

```
ffmpeg -f qtkit -r 30 -i "0" -f mpeg1video -b:v 1000k -s 640x480 http://wot.city:8100/video/555ada050757f8140300000/send
```

## Linux

```
ffmpeg -s 640x480 -f video4linux2 -i /dev/video0 -f mpeg1video -b 800k -r 30 http://wot.city:8100/video/5550937980d51931b3000009/send
```

## Windows

```
ffmpeg -y -f vfwcap -i list
ffmpeg -f vfwcap -r 30 -i "0" -f mpeg1video -b:v 1000k -s 640x480 http://wot.city:8100/video/555ada050757f8140300000/send
```

## 7688

```
opkg update
opkg install ffmpeg
```