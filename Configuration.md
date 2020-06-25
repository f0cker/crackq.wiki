**Configuration**
------------


![Docker Diagram](https://github.com/f0cker/crackq/blob/master/docs/docker_diagram.jpg)


**CrackQ Config**

Before running the application for the first time the config *crackq.conf* file will need to be completed relevant to the installation environment, setting the paths to the required files for cracking. The following changes are required before running the application for the first time:

```
[wordlists]
leaks: /var/crackq/files/leaks.txt
```
The default hashcat rules will be automatically setup and included within the config file.

You will also want to change the application's secret keys under [app]:


```
[app]
SECRET_KEY: sz7UWKnhfyOT--HqFdd4fKCtiJBXuxghIGCkuncUERE
```

You can use the following commands to generate secure keys:

*python3 -c 'import secrets; print(secrets.token_urlsafe())'*


Put your wordlists in /var/crackq/files, then move your modified config file to here:

*mv crackq.conf /var/crackq/files/*

Then modify the config file to your needs, specifically pointing it to your wordlists and any additional rules.

**NGINX Config**

To configure nginx, all config files are loaded from /var/crackq/files/nginx/, example configuration files are provided in ./cfg.
You will need to update the nginx config for your environment. This should just be a matter of editing the following line in ./cfg/crackq_nginx.conf and adding your cert file/key:

```
server_name crackq.org;
```

This file will then be copied to */var/crackq/files/nginx/* during installation.

TLS certs need to be placed here:

```
/var/crackq/files/nginx/conf.d/certificate.pem
/var/crackq/files/nginx/conf.d/private.pem
```

Or if you really want to you can use self signed certs by using the below OpenSSL commands:

```
openssl x509 \
       -in crackq.org.crt \
       -signkey crackq.org.key \
       -x509toreq -out crackq.org.csr

openssl req \
       -newkey rsa:4096 -nodes -keyout crackq.org.key \
       -x509 -days 365 -out crackq.org.crt

openssl x509 \
       -signkey crackq.org.key \
       -in crackq.org.csr \
       -req -days 365 -out crackq.org.crt

cp crackq.org.crt /var/crackq/files/nginx/conf.d/certificate.pem
cp crackq.org.key /var/crackq/files/nginx/conf.d/private.pem

chown crackq:crackq /var/crackq/files/nginx/conf.d/ && chmod -R 660 /var/crackq/files/nginx/conf.d/ 
```

Or if your box is on the public Internet (AWS EC2 for instance) you can use certbot/letsencrypt:

```
sudo apt-get install python-certbot
sudo certbot certonly --standalone -d crackq.org
sudo cp /etc/letsencrypt/keys/fullchain.pem /var/crackq/files/nginx/conf.d/certificate.pem
sudo cp /etc/letsencrypt/keys/privkey.pem /var/crackq/files/nginx/conf.d/private.pem
```

Don't forget to set the permissions accordingly if they are not already, config files should be only accessible to the crackq users (uid:1111).

You are now ready to launch the application using the containers you just built, this is done with the following docker-compose command (from the crackq dir):

```
sudo docker-compose -f docker-compose.nvidia.yml up --build
```

Or you can daemonize with the following command:

```
sudo docker-compose -f docker-compose.nvidia.yml up -d
```

There are multiple docker-compose files to choose from, the above is for a setup using Nvidia, though you could alternatively use docker-compose.opencl.yml, docker-compose.amd.yml or docker-compose.dev.yml depending on your setup. Compose files with *wldapserver* will additionally boot the OpenLDAP container.

**Benchmark**

Finally, you will need to run a system benchmark, which unfortunately takes up to an hour. The good news is you only need to do this once per system. CrackQ uses this information when chosing to enable the brain. In a separate window execute the benchmark script from within the crackq container:

```
sudo docker exec -it crackq /opt/crackq/build/benchmark.sh
```

Also update the supported hash modes list:

```
sudo docker exec -it crackq python3 crackq/update_hashtypes.py
```


The above scripts will create 2 files used by hashcat (/var/crackq/files/sys\_benchmark.txt & /var/crackq/files/hashm\_dict.json ). The benchmarking requirement will likely be removed in later versions.

You can now stop the containers using CTRL-C and you are ready to setup authentication.


**Authentication Setup**
---------------

There are currently 3 options for authentication - SQL, LDAP or SAML2. **There is a demo LDAP server docker container you can use (See Demo LDAP Configuration below).**


**SQL Authentication Configuration**

If you're using local application authentication you just need to set the following entry in the config file:

```
[auth]
type: sql
```

You will need to also add an initial admin account with the below command (follow the prompts):

```
sudo docker exec -it crackq /usr/bin/python3 /opt/crackq/build/crackq/add_admuser.py
```

...and that's it, skip to notification settings then run the application.

**LDAP Configuration**

Specify the auth type and location of the LDAP server in the crackq.conf. The following settings should be populated:

```
[auth]
type: ldap
ldap_server: ldaps://xxx.xxx.com
ldap_base: dc=example,dc=org
group: domain\Domain Users
```

**SAML2 Configuration**

Specify the manifest XML file location for your SAML2 IDP service within the config file and add the entity ID which is usually the server URL. Additionally, set the certificaate files. These can be reused form the NGinx certs and will be used to sign requests, though most setups don't sign requests, just the response from the IDP service.

The SAML manifest is a URL pointing to the IDP server manifest xml. For MS this is usually located at /FederationMetadata/2007-06/FederationMetadata.xml. The file 'meta_file' is a location to store this locally.

```
[auth]
type: saml2
saml_manifest: https://sso.xxx.com/FederationMetadata/2007-06/FederationMetadata.xml
meta_file = /var/crackq/files/saml/idp_meta_file.xml
entity_id = https://crackq.xxx.com
group = domain\Domain Users
sp_cert_file = /var/crackq/files/saml/certificate.pem
sp_key_file = /var/crackq/files/saml/private.key

```

Generate a metadata file for our side by using the following command:

```
sudo docker exec -it crackq make_metadata.py ./crackq/sp_conf.py > /<insert-accessible-path>/sp_meta_file.xml
```

This can be used to import on the authenticating IDP server to allow the CrackQ server to act as the SP. So the next step should be to import this to the authenticating IDP server.

Specify the group to use for authorization requests, this is the domain group in the case of MS ADFS. This file can be provided to the IDP administrators to permit authentication form this SP (CrackQ).

**Demo LDAP Configuration**

Skip this part if you are using your own LDAP server or SAML2 auth.

Firstly, point the configuration file to the internal LDAP server:

```
[auth]
type: ldap
ldap_server: ldap://ldap.crackq.org
group: domain\Domain Users
```

Adding users using the demo LDAP server container:
Generate LDAP SHA hash:

```
sudo docker exec ldap.crackq.org slappasswd -h {SSHA} -s <new-password>
```

Copy one of the example LDIF files:

```
cp ./docker/openldap/bootstrap/crackq_user1.ldif ./docker/openldap/bootstrap/<user>.ldif
```

Then modify the file to your chosen username and insert the above generated SHA hash.

Add the LDAP user from the LDIF file:

```
sudo docker exec ldap.crackq.org ldapadd -x -D 'cn=admin,dc=example,dc=org' -w <admin-password> -f /container/service/slapd/assets/config/bootstrap/ldif/custom/test.ldif -H ldap://localhost
```
Or to prompt for password:

```
sudo docker exec ldap.crackq.org ldapadd -x -D 'cn=admin,dc=example,dc=org' -W -f /container/service/slapd/assets/config/bootstrap/ldif/custom/test.ldif -H ldap://localhost
```


The default admin account is created when the container is initially run, the password for this account is set within the docker compose file (docker-compose.xxx.yml, where xxx is dependant on your driver setup). **Don't forget to change this after the container is initialized.**
Also modify any of the other LDAP config options there as needed.

Just to reiterate, it is not recommended to use the demo LDAP server in production without further hardening. However, there is a task to do this on the project roadmap.


Notification Settings
--------------

CrackQ currently supports notifications via email using SMTP. I will add another notification method in the future, but haven't decided which one yet. If you would like to see Slack, Telegram, SMS or some other notification added please let me know and I'll go with the majority.

Add your relevant SMTP mail server settings to the config file: 

```
[notify]
mail_server: mail.crackq.org
mail_port: 465
src: crackq@crackq.org
inactive_time: 20
tls: True
```

The inactive_time setting is the time to wait since last user activity before sending event notifications in minutes (there's no sense sending email if you're actively looking at the progress).

If you need to provide credentials to the SMTP server you will need them as environment variables, which will be passed to the crackq docker container before you execute docker-compose:
```
export MAIL_USERNAME=<your-mail-username>
export MAIL_PASSWORD=<your-mail-password>
```

Run The Application
------------

That's it you're all done with the installation/configuration! Run the docker containers again with:

```
sudo docker-compose -f docker-compose.nvidia.yml up --build
```
