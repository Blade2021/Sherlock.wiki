## Command Index:
[Guild Settings](https://github.com/Blade2021/Sherlock/wiki/Commands#guild-settings)  
1. [Log Channel](https://github.com/Blade2021/Sherlock/wiki/Commands#log-channel)  
1. [Change prefix](https://github.com/Blade2021/Sherlock/wiki/Commands#prefix-change---default-)  
1. [Self Roles](https://github.com/Blade2021/Sherlock/wiki/Commands#self-roles)  
1. [Language Filtering](https://github.com/Blade2021/Sherlock/wiki/Commands#language-filtering)  
1. [Embed Filtering](https://github.com/Blade2021/Sherlock/wiki/Commands#embed-filtering---default-0)  
1. [Welcome Messages](https://github.com/Blade2021/Sherlock/wiki/Commands#welcome-messages)  
1. [Moderator Roles](https://github.com/Blade2021/Sherlock/wiki/Commands#moderator-role-assignment)  
1. [Channel Exceptions](https://github.com/Blade2021/Sherlock/wiki/Commands#channel-exceptions)  
1. [Archive Category](https://github.com/Blade2021/Sherlock/wiki/Commands#archive-category)  
1. [Leave](https://github.com/Blade2021/Sherlock/wiki/Commands#leave)  
  
[Moderator Commands](https://github.com/Blade2021/Sherlock/wiki/Commands#moderation-commands)  
1. [Muting](https://github.com/Blade2021/Sherlock/wiki/Commands#muting)  
1. [Timed events](https://github.com/Blade2021/Sherlock/wiki/Commands#timed-events)  
1. [Infractions](https://github.com/Blade2021/Sherlock/wiki/Commands#infractions)  
1. [Channel Cooldowns](https://github.com/Blade2021/Sherlock/wiki/Commands#channel-cooldown-features)  
1. [Auto Roles](https://github.com/Blade2021/Sherlock/wiki/Commands/#auto-roles)  

[Public Commands](https://github.com/Blade2021/Sherlock/wiki/Commands#public-commands)

## By default, Sherlock's Prefix is set to !
**Please use the appropriate command below to change it.**

# GUILD SETTINGS
**Currently ALL guild settings are still restricted to administrators only!**  

### Log Channel
The log channel is an essential part of Sherlock as this defines the channel that Sherlock will notify and log events.  By default this is set to null, Please set the channel id by mentioning it or using the ID of the channel.

It helps you get notifications like this:  
![Log Channel Example](https://i.imgur.com/55Bnfvg.png)

	!logChannel  - This will display the current channel id if available.  
	!logChannel #Example  
	!logChannel 4235666234242131312**  

### Prefix Change - Default !
Change the prefix to anything you wish.  **Spaces are not accepted.**  

	!setPrefix & - This will change the bot's prefix to &  


### Self Roles
Self roles allow you to create a trigger that will toggle a role for a user when they use your trigger.  Example: I want to create a role called Smarties that will get applied when people type "!school".  This is easily done by assigning "school" to the Smarties's role ID.

Syntax Example:  

	!addSelfRole School 386701951662030858  
	!removeSelfRole School - This will remove the role from the assignable roles 
	!getSelfRoles - Get a list of self assignable roles.

### Language Filtering
The language filtering option of the bot allows admins to set/remove words that will trigger a warning to a user in chat when the word is used.  After the warning is sent, the user will have 60 seconds to edit the inappropriate language out of the message or it will be deleted automatically.  

	!lfadd  
	!lfremove  
	!lflist 

### Embed Filtering - Default 0
The embed filter allows a limit of embeds per x amount of messages in a channel.  This is helpful to keep less gif walls and more conversation going.  Use the commands below to get/set the embed filter.  

Level 0  | Disabled  
Level 1  | Allow 2 Embeds per 10 messages  
Level 2  | Allow 2 Embeds per 20 messages  
Level 3  | Allow 2 Embeds per 30 messages  

	!embedFilter - Get the current filter level  
	!embedFilter [0-3] - Set the Filter level  

### Welcome Messages
Sherlock supports sending welcome messages to users upon joining your server in either a designated welcome channel on the server or through direct messages directly to the user.  To help prevent spam, it also supports an automatic deletion after a definable time period. 

### REGEX is also supported for welcome messages:  
**{user.name}** will be replaced by the User's effective name  
**{user.mention}** will be replaced by mentioning the user.  
**{guild.name}** will be replaced by the guild's name.  

	!welcomeMessage [message] - Set the welcome message to be sent.  
	!welcomeMethod [0-2] - Set the method to use when welcoming.  0 - Disabled, 1 - Guild Server, 2 - Direct messages  
	!welcomeChannelID [ChannelID] - Set the welcome channel if you do not want to use the guild server default channel.  
	!welcomeTimeout [Integer] - Set the amount of seconds to wait before the welcome message is deleted.

### Moderator Role Assignment
Sherlock supports customizable mod roles.  This allows you to designate what roles will have access to any assortment of commands as you wish.  This 
 is made possible using the binary system.  

Mute - **1**  _(Both mute and unmute)_  
Infraction System - **2**  _(Submit infractions and get infraction list)_  
Channel Cooldown - **4**  _(Place a channel on cooldown)_  
Archive/Retrieve Channel - **8**  _(Push a channel to the designated archive category)_  
Auto Roles - **32**  _(Set a role that is given to a user when they first join)_  


To give a mod access to mute and cooldown but not infractions, you would set your value to 5.  
To give them only access to mute, you would set your value to 1.  
To set your permissions to all, you would set it to 7.  

**You are simply going to take the sum of all permissions you want to give to a role.**  

	!addModRole [Role ID] [Permission Value] - Designate a new role as a mod role with permissions.  
	!removeModRole [Role ID] - Remove a mod role.  
	!updateModRole [Role ID] [Permission Value] - Update an existing mod role  
	!getModRoles - Get a list of current mod roles.  

### Channel Exceptions
The exception list is a option to disable a monitor/filter for a particular channel.  This is currently only enabled for the Embed Filter, however there is a high possiblity for more options to be added at a later date.

**To add a channel as an exception for the embed filter, use 1 for the Integer.**

	!addException [ChannelID] [Integer] - Add a channel to the exception list.
	!removeException [ChannelID] - Removes a channel from the exception list.
	!getExceptions - Get a list of all exceptions


### Archive Category
Setting an archive category allows you to move channels to and from the archive category fluently.  Sherlock will lock the channel so that no more messages can be written in the channel, then restore permissions if the channel is returned.

	!setArchiveCategory [Category ID] - Set the archive category.
	!setArchiveCategory [Category Name] - Set the archive category using its name.  
                         This method will take the first one found if multiple categories are found with the same name.

	!archiveChannel [#MentionedChannels] - Sends mentioned channels to the archive category
	!returnChannel [#MentionedChannels] - Returns a channel from the archive category back to the original category.


### Leave
If you would like Sherlock to leave your guild, just type the command below.  All guild related data will be removed upon leaving so please take this into consideration.  

	!leave


***

# MODERATION COMMANDS
By default all of these commands are set to server administrators only.  The commands below CAN be allowed to any role you define using the permission system above.

### Muting
**Permission: 1**  
By default, when Sherlock is brought into a server, it automatically creates a special role called Mute.  This role is then applied to all channels (voice and text) to disallow a user to type, or speak in these channels.  This allows you to mute a user, removing their ability to type/speak in a channel without hindering their reading ability.  Sherlock is autonomous as it applies this role to all new channels and categories that are made.  No need to worry if your junior admin applied the mute role correctly to a new channel.

	!mute @name  
	!mute 386701951662030858  

### Timed Events
Timed events pretty much speak for themselves.  If you want to mute/ban someone for a certain amount of time without having to remember to unban them or unmute them.  Just apply the time flag to the command.

	!mute @name -t 20h  
	!mute 386701951662030858 -t 20m  

### Infractions
**Permission: 2**  
Infractions are like keeping track of penalties against bad users.  An admin can flag a user with an infraction for being disrespectful which then other admins can check later if the user is causing more trouble. 

	!infract @user Being disrespectful  
	!infract DUID Being disrespectful  
	!lookup @user 
	!lookup DUID 

### Channel Cooldown Features
**Permission: 4**  
The channel cooldown option allows you to autonomously remove the ability to write in a channel for all roles.  (Excluding Admin Roles) This is most useful when a conversation has become heated in a discord channel and the easiest way to defuse the situation is to have everyone focus on other things for a bit.

	!cooldown - Enables the cooldown  
	!cooldown reset - Resets the cooldown

**All write permissions that are changed while a channel is on cooldown will be overwritten when the cooldown is reset!**

### Auto Roles
**Permission: 32**  
Auto roles are roles that are given to a user automatically when they join a server.  All members that are currently in the server before Sherlock joined will be ignored.

	!addAutoRole RoleID  
	!removeAutoRole RoleID  
	!getAutoRoles  

# Public Commands

	!settings - get a link to this wiki page  
	!commands - get a link to this wiki page  
	!topic - Post the channel's topic into chat.  
	!info - Get a brief amount of info about the BoT.  
	!ginfo - Get a brief amount of info about the Guild.  