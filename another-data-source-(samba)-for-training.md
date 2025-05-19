# These commands must be run inside the container:

```
mkdir -p /samba_4090/
echo "Montando /samba_4090/..."
mount -t cifs //192.168.1.44/intercambio_ia /samba_4090/ -o username=ecapture,password=eCapture22$,port=445,file_mode=0777,dir_mode=0777,iocharset=utf8
```