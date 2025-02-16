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

### Step 8: Run a Test Container

sudo docker run hello-world   
