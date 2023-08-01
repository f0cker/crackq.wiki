**THIS PAGE IS NOW DEPRECIATED DUE TO CENTOS BEING EOL**

**Setup Docker**
--------------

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


**NOTE: Nvidia runtime support is required, so this is the reason for using the latest version from the repo above. It's not supported in the version from the repo, at the time of writing. Same goes for docker-compose**


**Install docker-compose**

See here for latest version https://docs.docker.com/compose/install/#install-compose.

```
sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

<br>


**Install Drivers**
--------------

To Install OpenCL drivers follow the guide here:
https://github.com/intel/compute-runtime/blob/master/documentation/BUILD_Centos.md

Or

For Nvidia you will need the nvidia container runtime package installed. Follow the steps here:
https://github.com/NVIDIA/nvidia-docker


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

When you have finished the pre-installation you then need to run the install script. It requires just one argument which is your preferred driver/os setup. This is the OS used by the docker container so it doesn't necessarily need to be the same as the host OS:

```
sudo ./install.sh docker/opencl/ubuntu
```

OR

```
sudo ./install.sh docker/nvidia/centos
```

After this the docker images will be built. However, some configuration is needed before launching. See [Configuration](https://github.com/f0cker/crackq/wiki/Configuration) page.
