The purpose of this n2s is to provide the minimal documentation on how I've setup my Windows machine for modern development with Linux & Docker.  

# WSL

### Enable WSL
Enable WSL from Windows fetures dialog (Turn Windows features on and off). Locate the "Windows Subsystem for Linux" feature and put a tick in the box. Save & reboot.

### Install linux
Find your Linux distro (Ubuntu) from the available distributions in the Microsoft store and install. Launch an instance of your newly installed Ubuntu (Start menu) and provide the details for your new Linux user account (the user is automatically added to the sudo group).

# Docker
Docker daemon cannot be run on WSL. We need to run the Docker daemon in Windows and connect to it from WSL.

### Install & configure Docker for Windows (Docker desktop)
qwerty...

### Install & configure Docker & Docker Compose on WSL/Ubuntu
qwerty...

# Kubernetes
Docker for Windows comes with a standalone Kubernetes server which can be used for local development and testing.

### Enable Kubernetes on Docker desktop
Open the Docker settings dialog and navigate to the kubernetes tab and put a tick in the box.

![alt text](img/enable-kubernetes.PNG)

### Install kubectl on WSL/Ubuntu
Download the latest version of kubectl with the following command:

``curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl``

make it executable:

`chmod +x ./kubectl`

move to PATH.

`sudo mv ./kubectl /usr/local/bin/kubectl`

and test:

`kubectl version`

For additional details and optional configurations check the [official guide](https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl-on-linux).

### Configure kubectl
Enabling kubernetes creates a .kube/config file in your user directory:

`C:\Users\<your_user_name>\.kube\config`

We need to create a link to this configuration from WSL to be able to connect to kubernetes server remotely from kubectl running on WSL:

`ln -sf /c/users/<your_user_name>/.kube/config ~/.kube/config`

Test the connection:

`kubectl cluster-info`

# Remote development with VSCode
Install the Remote - WSL extension to VSCode...