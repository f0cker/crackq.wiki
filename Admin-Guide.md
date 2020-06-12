**Admin Guide**

![Docker Diagram](https://github.com/f0cker/crackq/blob/master/docs/docker_diagram.jpg)

To start the application use the following

```docker-compose -f docker-compose.nvidia.yml up --build```

To wipe all images/containers and start fresh build use:

```docker system prune -a```

Some admin scripts are included under /utils, these are very rough small scripts which I am adding to as the need arises.

---------
**User Guide**

To use the queue a JavaScript GUI is available by browsing to the web server root: https://crackq.xxx.com

Where crackq.xxx.com is the name used during the configuration/install process (set within crackq_nginx.conf), as outlined in *install.txt*.

Alternatively, a Python client is provided at: https://github.com/f0cker/crackq_client 

**Further Notes**

The following files are used during operation for logging and state management:

* /var/crackq/logs/crackq.log - log file
* /var/crackq/logs/crackqdb.sqlite - sqlite user db
* /var/crackq/logs/crackq.conf - config file