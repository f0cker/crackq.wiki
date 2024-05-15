**Setup Docker**
--------------


**Install Docker CE on Ubuntu**

Follow the guide here to install docker/docker-compose:

https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository

Note: ensure the compose plugin (docker-compose-plugin) is installed during this process

<br>


**Install Drivers**
--------------


To Install OpenCL drivers follow the guide here:

https://www.intel.com/content/www/us/en/docs/oneapi/installation-guide-linux/2023-0/apt.html

```
wget -O- https://apt.repos.intel.com/intel-gpg-keys/GPG-PUB-KEY-INTEL-SW-PRODUCTS.PUB | gpg --dearmor | sudo tee /usr/share/keyrings/oneapi-archive-keyring.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/oneapi-archive-keyring.gpg] https://apt.repos.intel.com/oneapi all main" | sudo tee /etc/apt/sources.list.d/oneAPI.list
sudo apt update
sudo apt install intel-oneapi-runtime-libs intel-oneapi-runtime-opencl
```

Or

Install the latest Nvidia driver from here:
https://www.nvidia.com/en-gb/geforce/drivers/

**Ubuntu Nvidia Runtime Install**

The Nvidia Runtime container toolkit is required to pass the GPUs through to the Docker containers

```
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
sudo apt-get install nvidia-container-runtime
sudo nvidia-ctk runtime configure --runtime=docker
sudo systemctl restart docker
```

See here for possible changes if installing with the above commands fails:
https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html

Or

**ADD AMD GUIDE HERE**

**Installation**
--------------

Start with cloning the repo or download and extract the latest release:

```git clone https://github.com/f0cker/crackq```


When you have finished the pre-installation you then need to run the install script. It requires just one argument which is your preferred driver/os setup. This is the OS used by the docker container so it doesn't necessarily need to be the same as the host OS:

```
sudo ./install.sh docker/opencl/ubuntu
```

Or

```
sudo ./install.sh docker/nvidia/ubuntu
```

After this the docker images will be built. However, some configuration is needed before launching. See the [Configuration](https://github.com/f0cker/crackq/wiki/Configuration) page for the next steps.

**Note:**
There is an open issue with some versions of Docker/Docker-compose where docker-compose does not recognise the Nvidia runtime. If you see this error:

```
ERROR: for crackq Cannot create container for service crackq: Unknown runtime specified nvidia
```

Apply the workaround noted [here](https://github.com/docker/compose/issues/6691#issuecomment-515741713). Which is just adding the following to your */etc/docker/daemon.json* file:

```
{
    "runtimes": {
        "nvidia": {
            "path": "/usr/bin/nvidia-container-runtime",
            "runtimeArgs": []
        }
    }
}
```