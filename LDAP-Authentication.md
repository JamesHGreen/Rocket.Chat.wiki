## Configuring

To configure LDAP authentication, edit /server/lib/ldap.coffee and change LDAP_DEFAULTS.url to the desired host.

## Logging in

On client, just call Meteor.loginWithLDAP('username', 'password', { dn: 'your_custom_dn' });

## Work in Progress

We're still working on having an admin page '/settings' that would allow one to configure Rocket.Chat app definitions, such as LDAP host.

We're also not experts on LDAP, so there might be lots of features we don't know about and we'd love to have your comments and feedback of what we can do to improve it.