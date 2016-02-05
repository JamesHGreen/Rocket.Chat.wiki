# Below is a list of available permissions in Rocket.Chat and their purpose #

If you can fill in some of the missing details in this article then please do so. 

Permission changes are immediate and transparent.  Users do not need to logout, login or refresh to permission changes. 

Roles are broken down into the following:

* admin
* moderator
* owner
* user
* bot
* livechat-agent
* livechat-manager
* livechat-guest

Permissions are broken down into the following:

* access-mailer
* access-permissions = Accessible from Administration -> Permissions module.  Modify permissions for various roles.  
* add-oauth-service
* add-user
* assign-admin-role = Accessible from Administration -> Users module.  Permission to promote user to Admin.  Requires view-user-administration permission.
* ban-user
* bulk-create-c
* bulk-register-user
* create-c = Permission to create a public channel.
* create-p = Permission to create a private group.
* delete-c = 
* delete-d
* delete-message
* delete-p
* delete-user
* edit-message
* edit-other-user-active-status = Accessible from Administration -> Users module.  Permission to enable or disable other accounts.
* edit-other-user-info = Accessible from Administration -> Users module.  Permission to change other user's name, username or email address.
* edit-other-user-password = Accessible from Administration -> Users module.  Permission to modify other user's passwords.  Requires edit-other-user-info permission.
* edit-privileged-setting
* edit-room
* mail-messages
* manage-assets
* manage-integrations
* manage-oauth-apps
* mute-user = Mute another user
* remove-user 
* run-migration
* set-moderator
* set-owner = Ability to set other users as owner of a public channel.
* view-c-room = Ability to view public chat rooms. 
* view-d-room = Ability to view direct messages.  Does not affect ability to begin / start a direct message with another user. 
* view-full-other-user-info = View full profile of other users including account creation date, last login, etc..
* view-l-room
* view-livechat-manager
* view-other-user-channels
* view-p-room
* view-privileged-setting = 
* view-room-administration = Enables Administration -> Rooms module.  Enables ability to view public, private and direct message statistics.  Does not include the ability to view conversations or archives. 
* view-statistics = Enables Administration -> Info module. Enables ability to view system statistics such as number of users logged in, number of rooms, operating system information.
* view-user-administration = Enables Administration -> Users module.  Only includes read-only list view of other user accounts.  No user account information is accessible with this permission.


