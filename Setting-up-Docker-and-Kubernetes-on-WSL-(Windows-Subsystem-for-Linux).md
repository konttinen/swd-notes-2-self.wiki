The purpose of this N2S is to provide the minimal documentation on how I've setup my Windows machine for modern development with Linux & Docker.  

# WSL

### Enable WSL
Enable WSL from Windows fetures dialog (Turn Windows features on and off). Locate the "Windows Subsystem for Linux" feature and put a tick in the box. Save & reboot.

### Install Linux
Find your Linux distro (Ubuntu) from the available distributions in the Microsoft store and install. Launch an instance of your newly installed Ubuntu (Start menu) and provide the details for your new Linux user account (the user is automatically added to the sudo group).

Make sure that $HOME/.local/bin is set on your WSL $PATH:

```console
$ echo "export PATH=$PATH:$HOME/.local/bin" >> ~/.profile && source ~/.profile
```

The above adds your ~/.local/bin to the PATH, so that is always set when a terminal is started, and loads it immediately.

# Docker
Docker daemon cannot be run on WSL. We need to run the Docker daemon in Windows and connect to it remotely with Docker CLI from WSL.

### Install & configure Docker for Windows (Docker desktop)
First do the basic installation and configuration of Docker for Windows according to the [official guide](https://docs.docker.com/docker-for-windows/install/).

After a successfull installation open the Docker settings dialog and navigate to the General tab. Locate the "Expose daemon on tcp..." setting and put a tick in the box. We need this to be able to remotely connect with a Docker CLI from WSL to the Docker daemon running on Windows.

![alt text](img/expose-daemon.PNG)

_We are using Docker only for local development work, so don't worry too much about not using TLS..._

### Install Docker CLI & Docker Compose on WSL/Ubuntu
Update the apt package index:

```console
$ sudo apt-get update
```

Install packages to allow apt to use a repository over HTTPS:

```console
$ sudo apt-get install \
      apt-transport-https \
      ca-certificates \
      curl \
      gnupg-agent \
      software-properties-common
```

Add Docker’s official GPG key:

```console
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```

Verify that you now have the key with the fingerprint 9DC8 5822 9FC7 DD38 854A E2D8 8D81 803C 0EBF CD88, by searching for the last 8 characters of the fingerprint.

```console
$ sudo apt-key fingerprint 0EBFCD88

pub   rsa4096 2017-02-22 [SCEA]
      9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
sub   rsa4096 2017-02-22 [S]
```

Use the following command to set up the stable repository:

```console
$ sudo add-apt-repository \
      "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
      $(lsb_release -cs) \
      stable"
```

Update the apt package index.

```console
$ sudo apt-get update
```

Install the latest version of Docker CLI:

```console
$ sudo apt-get install docker-ce-cli
```

Add your user to docker group to avoid typing sudo all the time:

```console
$ sudo usermod -aG docker $USER
```

_Log out and back in for this to take effect!_

Install Python and PIP:

```console
$ sudo apt-get install -y python python-pip
```

Install Docker Compose into your user's home directory:

```console
$ pip install --user docker-compose
```

Test that everything works:

```console
$ docker info
```

```console
$ docker-compose --version
```

### Configure Docker CLI on WSL
You want to set the Docker daemon socket for the Docker CLI to connect to with the DOCKER_HOST environment variable.

```console
$ echo "export DOCKER_HOST=tcp://localhost:2375" >> ~/.bashrc && source ~/.bashrc
```

The above adds the line to .bashrc, so that is always set when a terminal is started, and loads it immediately.

# Kubernetes
Docker for Windows comes with a standalone Kubernetes server which can be used for local development and testing.

### Enable Kubernetes on Docker desktop
Open the Docker settings dialog and navigate to the kubernetes tab and put a tick in the box.

![alt text](img/enable-kubernetes.PNG)

### Install kubectl on WSL/Ubuntu
Download the latest version of kubectl with the following command:

````console
$ curl -LO https://storage.googleapis.com/kubernetes-release/release/`curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt`/bin/linux/amd64/kubectl
````

make it executable:

```console
$ chmod +x ./kubectl
```

move to PATH.

```console
$ sudo mv ./kubectl /usr/local/bin/kubectl
```

and test:

```console
$ kubectl version
```

For additional details and optional configurations check the [official guide](https://kubernetes.io/docs/tasks/tools/install-kubectl/#install-kubectl-on-linux).

### Configure kubectl
Enabling kubernetes creates a .kube/config file in your user directory `C:\Users\<your_user_name>\.kube\config`

We need to create a link to this configuration from WSL to be able to connect to kubernetes server remotely from kubectl running on WSL:

```console
$ ln -sf /c/users/<your_user_name>/.kube/config ~/.kube/config
```

Test the connection:

```console
$ kubectl cluster-info
```

# Remote development with VSCode
Install the Remote - WSL extension to VSCode...