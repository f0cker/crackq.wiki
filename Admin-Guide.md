### Running the application

![Docker Diagram](https://github.com/f0cker/crackq/blob/master/docs/docker_diagram.jpg)

To start the application use the following

```sudo docker-compose -f docker-compose.nvidia.yml up```

Or to demonise:

```sudo docker-compose -f docker-compose.nvidia.yml up -d```

To wipe all images/containers and start fresh build use:

```sudo docker system prune -a```

Some admin scripts are included under /utils, these are very rough small scripts which I am adding to as the need arises.


### Rate Limiting

The NGINX container is setup to use fail2ban to restrict brute force guessing against the login page. If a user is unable to access the application and you don't know why, this is probably the reason. The below commands will help you troubleshoot in this case:

```sudo docker exec —-user root -it nginx fail2ban-client status```

```sudo docker exec —-user root -it nginx fail2ban-client get nginx-http-auth```

```sudo docker exec —-user root -it nginx fail2ban-client set nginx-http-auth unbanip x.x.x.x```

```sudo docker exec —-user root -it nginx fail2ban-client unban —all```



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