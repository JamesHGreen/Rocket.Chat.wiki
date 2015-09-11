## Configuring

To configure LDAP authentication, go to /admin/LDAP, enable LDAP and add configurations to connect with your LDAP server.

####Examples:

* Domain = domain.com (Active Directory Domain)
* Group = CN=ROCKET_ACCESS,CN=Users,DC=domain,DC=com (Access Control Group)
* Proxy User = rocket.service@domain.com or CN=rocket service,CN=Users,DC=domain,DC=com (DN or userPrincipalName)
* Proxy User password = urpass (Proxy Users password

For now (until we add more input fields to LDAP) set it like this: (This is based on the above assumptions, replace with your environment) 

####Logon with username:

* LDAP_Enable = True 
* LDAP_Dn = dc=domain,dc=com 
* LDAP_Url = ldap://ldapserver 
* LDAP_Port = 389 
* LDAP_Bind_Search = 
{"filter": "(&(objectCategory=person)(objectclass=user)(memberOf=CN=ROCKET_ACCESS,CN=Users,DC=domain,DC=com)(sAMAccountName=#{username}))", "scope": "sub", "userDN": "rocket.service@domain.com", "password": "urpass"}

####Logon with email address:

* LDAP_Enable = True 
* LDAP_Dn = dc=domain,dc=com 
* LDAP_Url = ldap://ldapserver 
* LDAP_Port = 389 
* LDAP_Bind_Search = 
{"filter": "(&(objectCategory=person)(objectclass=user)(memberOf=CN=ROCKET_ACCESS,CN=Users,DC=domain,DC=com)(mail=#{username}))", "scope": "sub", "userDN": "rocket.service@domain.com", "password": "urpass"}

####Logon with either email address or username:

* LDAP_Enable = True 
* LDAP_Dn = dc=domain,dc=com 
* LDAP_Url = ldap://ldapserver 
* LDAP_Port = 389 
* LDAP_Bind_Search = 
{"filter": "(&(objectCategory=person)(objectclass=user)(memberOf=CN=ROCKET_ACCESS,CN=Users,DC=domain,DC=com)(|(mail=#{username})(sAMAccountName=#{username})))", "scope": "sub", "userDN": "rocket.service@domain.com", "password": "urpass"}

## Logging in

When you enable LDAP the login form will login users via LDAP instead the internal account system.

## Work in Progress

We're not experts on LDAP, so there might be lots of features we don't know about and we'd love to have your comments and feedback of what we can do to improve it.