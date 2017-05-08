# To see installed docker version
root@sri-VirtualBox:/# docker version
Client:
 Version:      1.12.6
 API version:  1.24
 Go version:   go1.6.2
 Git commit:   78d1802
 Built:        Tue Jan 31 23:35:14 2017
 OS/Arch:      linux/amd64

Server:
 Version:      1.12.6
 API version:  1.24
 Go version:   go1.6.2
 Git commit:   78d1802
 Built:        Tue Jan 31 23:35:14 2017
 OS/Arch:      linux/amd64

# docker ps - lists the container
root@sri-VirtualBox:/# docker ps
CONTAINER ID        IMAGE               COMMAND                  CREATED             STATUS              PORTS                    NAMES
2f65a032affd        registry:2          "/entrypoint.sh /etc/"   24 hours ago        Up 2 hours          0.0.0.0:5000->5000/tcp   registry

