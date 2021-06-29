INCOMPLETE

Always backup your config files before updating.

CrackQ is configured to use the latest stable Haschat release, if you want to use the latest from git edit the file ./docker/common/setup.sh (commenting out the stable install lines and uncomment the git repo latest):

```
#install stable hashcat
wget https://github.com/hashcat/hashcat/archive/refs/tags/v6.2.1.tar.gz
tar xvfz v*.tar.gz && mv hashcat-* hashcat
#or install latest hashcat from git
#git clone https://github.com/hashcat/hashcat.git
```

The SQLite database is located at /var/crackq/files/crackqdb.sqlite and should automatically migrate previous database schemas when updating. However, if you experience any problems you can try the following: