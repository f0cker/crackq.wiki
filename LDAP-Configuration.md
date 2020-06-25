**LDAP Configuration**

Specify the auth type and location of the LDAP server in the crackq.conf. The following settings should be populated:

```
[auth]
type: ldap
ldap_server: ldaps://xxx.xxx.com
ldap_base: dc=example,dc=org
group: domain\Domain Users
```