# These commands must be run inside the container:

```
mkdir -p /<new_folder_inside_worker>/
echo "Montando /<new_folder_inside_worker>/..."
mount -t cifs //<host_ip>/<folder> /<new_folder_inside_worker>/ -o username=<user>,password=<password>,port=<port>,file_mode=0777,dir_mode=0777,iocharset=utf8
```

Replace for Samba server:

* `<host_ip>`: with the server's IP or DNS
* `<folder>`: with the folder the server shares and contains the data
* `<user>`: Samba user
* `<password>`: Samba password
* `<port>`: Samba port

Replace to create a folder inside the worker that will contain the data shared by the server:

* `<new_folder_inside_worker>`: with the folder you want to create