# Installing Docker on Ubuntu

### Step 1: Update System Packages

sudo apt update && sudo apt upgrade -y   

### Step 2: Install Required Dependencies

sudo apt install apt-transport-https ca-certificates curl software-properties-common -y   

### Step 3: Add Docker’s Official GPG Key

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg   

### Step 4: Add Docker Repository

echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null   

### Step 5: Install Docker Engine

sudo apt update && sudo apt install docker-ce docker-ce-cli containerd.io -y   

### Step 6: Verify Docker Installation

sudo systemctl status docker   
```
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo systemctl status docker 
● docker.service - Docker Application Container Engine
     Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
     Active: active (running) since Sun 2025-02-16 19:33:01 GMT; 15s ago
TriggeredBy: ● docker.socket
```
* **docker.service** is the Docker daemon, which manages container lifecycle operations.
* **Loaded**: loaded confirms that Docker's systemd service file is properly loaded.
* **Enabled**: vendor preset: enabled means Docker is set to start automatically at boot.
* **Active**: active (running) indicates Docker is currently running.
* **Since Sun 2025-02-16 19:33:01 GMT; 15s ago** shows the service was started 15 seconds ago.
* **TriggeredBy**: docker.socket means Docker uses a systemd socket for activation.

```
       Docs: https://docs.docker.com
   Main PID: 2800647 (dockerd)
      Tasks: 18
     Memory: 23.5M
        CPU: 360ms
     CGroup: /system.slice/docker.service
             └─2800647 /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock
```
* **Main PID**: 2800647 (dockerd) - The process ID of Docker Daemon (dockerd).
* **Tasks**: 18 - Number of active tasks (threads) handled by Docker.
* **Memory**: 23.5M - Docker daemon currently consuming 23.5MB of RAM.
* **CPU**: 360ms - Total CPU time used by Docker daemon.
* /usr/bin/dockerd -H fd:// --containerd=/run/containerd/containerd.sock - The command used to start Docker daemon.

```
Feb 16 19:33:00 vivekb-ThinkBook-16-G6-IRL systemd[1]: Starting Docker Application Container Engine...
Feb 16 19:33:00 vivekb-ThinkBook-16-G6-IRL dockerd[2800647]: time="2025-02-16T19:33:00.955295482Z" level=info msg="Starting up"
Feb 16 19:33:00 vivekb-ThinkBook-16-G6-IRL dockerd[2800647]: time="2025-02-16T19:33:00.955665287Z" level=info msg="OTEL tracing is not configured, using no-op tracer provider"
Feb 16 19:33:00 vivekb-ThinkBook-16-G6-IRL dockerd[2800647]: time="2025-02-16T19:33:00.955714477Z" level=info msg="detected 127.0.0.53 nameserver, assuming systemd-resolved, so using resolv.conf: /run/sy>
Feb 16 19:33:01 vivekb-ThinkBook-16-G6-IRL dockerd[2800647]: time="2025-02-16T19:33:01.027675327Z" level=info msg="Loading containers: start."
Feb 16 19:33:01 vivekb-ThinkBook-16-G6-IRL dockerd[2800647]: time="2025-02-16T19:33:01.593073162Z" level=info msg="Loading containers: done."
Feb 16 19:33:01 vivekb-ThinkBook-16-G6-IRL dockerd[2800647]: time="2025-02-16T19:33:01.606422580Z" level=info msg="Docker daemon" commit=4c9b3b0 containerd-snapshotter=false storage-driver=overlay2 versi>
Feb 16 19:33:01 vivekb-ThinkBook-16-G6-IRL dockerd[2800647]: time="2025-02-16T19:33:01.606623714Z" level=info msg="Daemon has completed initialization"
Feb 16 19:33:01 vivekb-ThinkBook-16-G6-IRL dockerd[2800647]: time="2025-02-16T19:33:01.639653644Z" level=info msg="API listen on /run/docker.sock"
Feb 16 19:33:01 vivekb-ThinkBook-16-G6-IRL systemd[1]: Started Docker Application Container Engine.
lines 1-22/22 (END)
```
### Step 7: Quit the docker 
Press q.  

# Run a Test Container

sudo docker run hello-world   
```
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo docker run hello-world   
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
e6590344b1a5: Pull complete 
Digest: sha256:e0b569a5163a5e6be84e210a2587e7d447e08f87a0e90798363fa44a0464a1e8
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```
This command runs the "hello-world" container to verify that Docker is installed and working correctly.   
#### Docker Searches for the Image Locally
```
Unable to find image 'hello-world:latest' locally
```
Docker first checks whether the hello-world image is available locally.  
Since it does not exist locally, Docker proceeds to pull it from Docker Hub.  

#### Pulling the Image from Docker Hub
```
latest: Pulling from library/hello-world
e6590344b1a5: Pull complete 
Digest: sha256:e0b569a5163a5e6be84e210a2587e7d447e08f87a0e90798363fa44a0464a1e8
Status: Downloaded newer image for hello-world:latest
```
* Docker pulls the "hello-world" image from the Docker Hub registry.  
* The image is identified by a unique SHA256 digest.  
* The pull is successful, and the image is now stored locally.  

#### Running the Container
```
Hello from Docker!
This message shows that your installation appears to be working correctly.
```
* Docker creates a container from the hello-world image.
* The container executes the application inside it, which prints "Hello from Docker!" to the terminal.
* Since this is a simple test container, it terminates after printing this message.

# Capturing docker exchange in Wireshark 
$ sudo wireshark   
and try applying the filter: 
host registry-1.docker.io    
![image](https://github.com/user-attachments/assets/1a0fa44a-b9d7-485a-99ff-aea353cc34ae)  
Find out the IP of the Docker host:  
```
nslookup registry-1.docker.io
Server:		127.0.0.53
Address:	127.0.0.53#53

Non-authoritative answer:
Name:	registry-1.docker.io
Address: 98.85.153.80
Name:	registry-1.docker.io
Address: 44.208.254.194
Name:	registry-1.docker.io
Address: 3.94.224.37
Name:	registry-1.docker.io
Address: 2600:1f18:2148:bc02:22:27bd:19a8:870c
Name:	registry-1.docker.io
Address: 2600:1f18:2148:bc00:5cac:48a0:7f88:7266
Name:	registry-1.docker.io
Address: 2600:1f18:2148:bc01:f43d:e203:cafd:8307
```
Enter the following filter in the Wireshark filter bar:  
```
ip.addr == 98.85.153.80 || ip.addr == 44.208.254.194 || ip.addr == 3.94.224.37
```
![image](https://github.com/user-attachments/assets/49ef6488-f3a5-4727-93b9-c9fcd115c7e9)

# Useful docker commands 
### List local images 
```
docker image ls 
permission denied while trying to connect to the Docker daemon socket at unix:///var/run/docker.sock: Head "http://%2Fvar%2Frun%2Fdocker.sock/_ping": dial unix /var/run/docker.sock: connect: permission denied

```
Permission denied. You need to run it as sudo.  
```
sudo docker image ls 
REPOSITORY    TAG       IMAGE ID       CREATED       SIZE
hello-world   latest    74cc54e27dc4   3 weeks ago   10.1kB
```
### To fetch details about the local docker image
```
sudo docker inspect hello-world 
```
[Docker Command Log](https://github.com/vivekbhadra/Indra/blob/main/docker_commands_log.txt  )

#### Remove the local docker image 
```
docker rmi hello-world
```
#### Error in removing the docker image 
```
sudo docker rmi hello-world 
Error response from daemon: conflict: unable to remove repository reference "hello-world" (must force) - container a7480c4bc32e is using its referenced image 74cc54e27dc4
```
A container seems to be using the docker image. Hence, cannot remove it.  
#### Check running containers 
```
sudo docker ps -a
CONTAINER ID   IMAGE         COMMAND    CREATED             STATUS                         PORTS     NAMES
b795e2af86b2   hello-world   "/hello"   6 minutes ago       Exited (0) 6 minutes ago                 nifty_kapitsa
f91eceb7a630   hello-world   "/hello"   11 minutes ago      Exited (0) 11 minutes ago                clever_dhawan
c88c1791bfe8   hello-world   "/hello"   12 minutes ago      Exited (0) 12 minutes ago                priceless_fermat
ded1f7e3e5d0   hello-world   "/hello"   12 minutes ago      Exited (0) 12 minutes ago                pedantic_williamson
d201077c2cd9   hello-world   "/hello"   12 minutes ago      Exited (0) 12 minutes ago                vibrant_moore
615a5256c90c   hello-world   "/hello"   13 minutes ago      Exited (0) 13 minutes ago                heuristic_wilbur
a7480c4bc32e   hello-world   "/hello"   15 minutes ago      Exited (0) 15 minutes ago                musing_satoshi
6ed4ad34b641   hello-world   "/hello"   15 minutes ago      Exited (0) 15 minutes ago                nice_buck
0186f2ef34bd   hello-world   "/hello"   15 minutes ago      Exited (0) 15 minutes ago                musing_colden
a593d5d59772   hello-world   "/hello"   16 minutes ago      Exited (0) 16 minutes ago                xenodochial_roentgen
7b6fb0a613da   hello-world   "/hello"   17 minutes ago      Exited (0) 17 minutes ago                beautiful_taussig
5417ec4e8b8d   hello-world   "/hello"   17 minutes ago      Exited (0) 17 minutes ago                bold_moore
f740a4ced619   hello-world   "/hello"   About an hour ago   Exited (0) About an hour ago             kind_wescoff
f98fa02fb409   hello-world   "/hello"   About an hour ago   Exited (0) About an hour ago             sharp_torvalds
```
As you can see there are multiple containers which are using hello-world. All of those seems to have exited.    
We need to remove all the stopped containers before we can remove the docker image.  

#### Remove all stopped containers
```
sudo docker rm $(sudo docker ps -aq) 
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo docker ps -a | grep hello
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ 
```
#### Remove the docker image 
```
sudo docker rmi hello-world 
Untagged: hello-world:latest
Untagged: hello-world@sha256:e0b569a5163a5e6be84e210a2587e7d447e08f87a0e90798363fa44a0464a1e8
Deleted: sha256:74cc54e27dc41bb10dc4b2226072d469509f2f22f1a3ce74f4a59661a1d44602
Deleted: sha256:63a41026379f4391a306242eb0b9f26dc3550d863b7fdbb97d899f6eb89efe72
```
# Build & Run Customised Image
### Create a docker file
* **Dockerfile**: The _Dockerfile_ is a text file that includes a set of instructions to define the environment, dependencies, and execution behavior of a Docker container.
* It does not have a file extension; it is simply named Dockerfile (with a capital "D" and no extension).
* This file is typically placed in the directory from which the docker build command is executed.
### Build the docker image 
$ sudo docker build -t myappimage .
```
[sudo] password for vivekb: 
[+] Building 32.7s (9/9) FINISHED                                                                                                                                                            docker:default
 => [internal] load build definition from Dockerfile                                                                                                                                                   0.0s
 => => transferring dockerfile: 162B                                                                                                                                                                   0.0s
 => [internal] load metadata for docker.io/library/ubuntu:latest                                                                                                                                       2.8s
 => [internal] load .dockerignore                                                                                                                                                                      0.0s
 => => transferring context: 2B                                                                                                                                                                        0.0s
 => [1/5] FROM docker.io/library/ubuntu:latest@sha256:72297848456d5d37d1262630108ab308d3e9ec7ed1c3286a32fe09856619a782                                                                                 4.8s
 => => resolve docker.io/library/ubuntu:latest@sha256:72297848456d5d37d1262630108ab308d3e9ec7ed1c3286a32fe09856619a782                                                                                 0.0s
 => => sha256:5a7813e071bfadf18aaa6ca8318be4824a9b6297b3240f2cc84c1db6f4113040 29.75MB / 29.75MB                                                                                                       4.3s
 => => sha256:72297848456d5d37d1262630108ab308d3e9ec7ed1c3286a32fe09856619a782 6.69kB / 6.69kB                                                                                                         0.0s
 => => sha256:3afff29dffbc200d202546dc6c4f614edc3b109691e7ab4aa23d02b42ba86790 424B / 424B                                                                                                             0.0s
 => => sha256:a04dc4851cbcbb42b54d1f52a41f5f9eca6a5fd03748c3f6eb2cbeb238ca99bd 2.30kB / 2.30kB                                                                                                         0.0s
 => => extracting sha256:5a7813e071bfadf18aaa6ca8318be4824a9b6297b3240f2cc84c1db6f4113040                                                                                                              0.5s
 => [2/5] RUN mkdir /app                                                                                                                                                                               0.2s
 => [3/5] RUN apt update                                                                                                                                                                               4.2s
 => [4/5] RUN apt install vim g++ -y                                                                                                                                                                  19.5s
 => [5/5] WORKDIR /app                                                                                                                                                                                 0.0s 
 => exporting to image                                                                                                                                                                                 1.0s 
 => => exporting layers                                                                                                                                                                                0.9s 
 => => writing image sha256:74ac74c5b50d0eb079a6d76302a817eda6bd9d0a2adcdb7ec8dcc89f5bb44259                                                                                                           0.0s 
 => => naming to docker.io/library/myappimage                                             
```
### Run the image 
```
sudo docker run -it myappimage 
root@c5c1702dbb1a:/app# 
```

### Remove the image
```
sudo docker rmi myappimage
Error response from daemon: conflict: unable to remove repository reference "myappimage" (must force) - container c5c1702dbb1a is using its referenced image 74ac74c5b50d
```
It says there is a container which is using the docker file. SO we need to firsrt stop that container.  
List all the docker images in the local machine.  
```
sudo docker ps -a
CONTAINER ID   IMAGE         COMMAND       CREATED         STATUS                     PORTS     NAMES
c5c1702dbb1a   myappimage    "/bin/bash"   7 minutes ago   Exited (0) 6 minutes ago             gifted_clarke
0a683db1431b   hello-world   "/hello"      9 hours ago     Exited (0) 9 hours ago               lucid_leavitt
```
From the status file it is evident all the containers have Exited.  
Remove all the stopped containers.  
```
sudo docker rm c5c1702dbb1a
c5c1702dbb1a

sudo docker rm 0a683db1431b
0a683db1431b
```
Now remove the docker image:  
```
sudo docker image rm myappimage 
Untagged: myappimage:latest
Deleted: sha256:74ac74c5b50d0eb079a6d76302a817eda6bd9d0a2adcdb7ec8dcc89f5bb44259
```
Now create a docker image called vivek:  
```
sudo docker build -t vivek .
```
List all the local docker images:  
```
sudo docker image ls 
REPOSITORY    TAG       IMAGE ID       CREATED          SIZE
vivek         latest    74ac74c5b50d   31 minutes ago   471MB
hello-world   latest    74cc54e27dc4   3 weeks ago      10.1kB
```
Run the newly created image:  
```
sudo docker run -it vivek
```
# Run hello world in C++ inside your docker 
### Run the docker 
```
sudo docker run -it vivek 
root@9f93f52ecca4:/app# 
```
### Write the Hello World program in the docker 
```
root@9f93f52ecca4:/app# vim myfile.c
#include <iostream>
int main()
{
	std::cout << "Hello World\n";
	return 0;
}
```
### Compile the Hello World program inside the docker 
```
root@9f93f52ecca4:/app# g++ myfile.c -o myfile 
```
### Run the Hello World inside the docker 
```
root@9f93f52ecca4:/app# ./myfile 
Hello World
```
# Docker Volume 

### Create a volume 
Run docker volume create my_volume on your host machine, not inside the container.  
```
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo docker volume create my_volume 
[sudo] password for vivekb: 
my_volume
```
### Run a new container with the volume
Run a container and attach the volume to /data inside the container. The /data directory inside the container is where the volume's contents will be accessible:   
```
docker run -it -v my_volume:/data --name my_container vivek
```
This will attach the new volume my_volume to the mount point /data inside the container. However, please note that the mount point doesn't have to be /data it can be any name you assign to it. Like, I changed the point point to /bhadra and ran the container and I can see there is a location /bhadra inside the docker:  
```
sudo docker run -it -v my_volume:/bhadra --name my_container vivek
root@bf4c515b5de3:/app# ls -la /bhadra/
total 8
drwxr-xr-x 2 root root 4096 Feb 17 08:04 .
drwxr-xr-x 1 root root 4096 Feb 17 08:14 ..
```
## Prove that docker volume is persistent 
### Step 1: Exit the Running Container
```
root@bf4c515b5de3:/app# exit
exit
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ 
```
### Step 2: Stop and Remove the Container
```
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo docker stop bf4c515b5de3
bf4c515b5de3

```
### Step 3: Start a New Container with the Same Volume
```
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo docker run -it -v bhadra:/bhadra --name new_container vivek
root@cdcc5612b7a8:/app# 
```
Can't see the file inside /bhadra in the container anymore.  
### Step 4: Verify if the volume exists on the host
```
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo docker volume ls 
DRIVER    VOLUME NAME
local     bhadra
local     my_volume
```
### Step 5: Check Where Docker Stores the Volume on the Host
```
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo docker volume inspect bhadra
[
    {
        "CreatedAt": "2025-02-17T08:26:51Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/bhadra/_data",
        "Name": "bhadra",
        "Options": null,
        "Scope": "local"
    }
]
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo docker volume inspect my_volume 
[
    {
        "CreatedAt": "2025-02-17T08:04:50Z",
        "Driver": "local",
        "Labels": null,
        "Mountpoint": "/var/lib/docker/volumes/my_volume/_data",
        "Name": "my_volume",
        "Options": null,
        "Scope": "local"
    }
]
```
```
sudo docker run -it -v my_volume:/data --name new_container vivek 
root@c6c675de3ba7:/app# 
root@c6c675de3ba7:/app# 
root@c6c675de3ba7:/app# 
root@c6c675de3ba7:/app# ls /data/
my_file.txt
root@c6c675de3ba7:/app# cat /data/my_file.txt 
Hello World!
```
### Where does the volume live in the host?
```
vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo ls -la /var/lib/docker/volumes
total 40
drwx-----x  4 root root   4096 Feb 17 08:26 .
drwx--x--- 12 root root   4096 Feb 16 19:33 ..
brw-------  1 root root 259, 2 Feb 16 19:33 backingFsBlockDev
drwx-----x  3 root root   4096 Feb 17 08:26 **bhadra**
-rw-------  1 root root  32768 Feb 17 08:26 metadata.db
drwx-----x  3 root root   4096 Feb 17 08:04 **my_volume**

vivekb@vivekb-ThinkBook-16-G6-IRL:~$ sudo ls -la /var/lib/docker/volumes/my_volume/_data/
total 12
drwxr-xr-x 2 root root 4096 Feb 17 08:17 .
drwx-----x 3 root root 4096 Feb 17 08:04 ..
-rw-r--r-- 1 root root   13 Feb 17 08:17 **my_file.txt**
```


