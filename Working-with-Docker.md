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

### Step 7: Run a Test Container

sudo docker run hello-world   
