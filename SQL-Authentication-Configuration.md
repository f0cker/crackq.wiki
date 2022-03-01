**SQL Authentication Configuration**

If you're using local application authentication you just need to set the following entry in the config file (default in the example crackq.conf):

```
[auth]
type: sql
```

You will need to also add an initial admin account with the below command and follow the prompts. Note the containers need to be running from the previous step:

```
sudo docker exec -it crackq /usr/bin/python3 /opt/crackq/build/crackq/add_admuser.py
```

...and that's it, skip to [notification](https://github.com/f0cker/crackq/wiki/Notification-Settings) settings (if you want to use notifications) then run the application.