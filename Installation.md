Install Guide
============


Pre-installation
----------------

**Dependencies**

This tool has the following requirements:

* Drivers
	* OpenCL drivers - these can be installed from a repository or downloaded from the relevant vendor. Tested using Intel runtime.
	* Nvida drivers
	* AMD drivers

* Docker

* Nvidia-runtime

* Docker-compose

It is recommended to have a hefty server build with ample RAM/CPU power. However, the application has been tested on a VM with 8 cores and 4GB RAM so there should not be any issues with resources given that the server will need a good amount of resources for cracking anyway.

**Pre-install Steps**

Install all requirements, namely docker, docker-compose and your choice of drivers. Below I have described the process to install on either CentOS or Ubuntu.

**Install Docker CE on CentOS**

```
sudo yum install -y epel-release
sudo yum install -y yum-utils device-mapper-persistent-data lvm2
```

Add the Docker repo and install (or use other preferred install method):

```
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
sudo yum install docker-ce docker-ce-cli containerd.io
```

**NOTE: Nvidia runtime support is required, so this is the reason for using the latest version from the repo above. It's not supported in the version from the Ubuntu repo, at the time of writing. Same goes for docker-compose**


**Install Docker CE on Ubuntu**

Guide taken from here here: https://docs.docker.com/v17.09/engine/installation/linux/docker-ce/ubuntu/#install-using-the-repository:

```
sudo apt-get install \
    apt-transport-https \
    ca-certificates \
    curl \
    software-properties-common

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository \
   "deb [arch=amd64] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) \
   stable"
sudo apt-get update
sudo apt-get install docker-ce
```

**Install docker-compose**
See here for latest version https://docs.docker.com/compose/install/#install-compose.

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```


**Install Drivers**

To Install OpenCL drivers follow the guide here:
https://github.com/intel/compute-runtime/blob/master/documentation/BUILD_Centos.md

Or

For Nvidia you will need the nvidia container runtime package installed. Follow the steps here:
https://github.com/NVIDIA/nvidia-docker

**Ubuntu Nvidia Runtime Install**
```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
sudo apt-get install nvidia-container-runtime
```

**CentOS Nvidia Runtime Install**
```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.repo | sudo tee /etc/yum.repos.d/nvidia-docker.repo

sudo yum install -y nvidia-container-toolkit
sudo systemctl restart docker
sudo yum install nvidia-container-runtime
```

Or

**ADD AMD GUIDE HERE**


**Installation**
--------------

When you have finished the initial configuration you then need to run the install script. It requires just one argument which is your preferred driver/os setup:

```
sudo ./install.sh docker/opencl/ubuntu
```

OR

```
sudo ./install.sh docker/nvidia/centos
```

After this the docker images will be built. However, some configuration is needed before launching. See [Configuration](https://github.com/f0cker/crackq/wiki/Configuration)) page.
