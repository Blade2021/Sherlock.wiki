# This page is being updated!  Please be patient as we update for the latest changes (Sherlock v2)  

## Command Index:
1. [Log Channel](https://github.com/Blade2021/Sherlock/wiki/Commands#log-channel)  
1. [Change prefix](https://github.com/Blade2021/Sherlock/wiki/Commands#prefix-change---default-)  
1. [Self Roles](https://github.com/Blade2021/Sherlock/wiki/Commands#self-roles)  
1. [Word Filtering](https://github.com/Blade2021/Sherlock/wiki/Commands#word-filtering)  
1. [Moderator Roles](https://github.com/Blade2021/Sherlock/wiki/Commands#moderator-role-assignment)  
1. [Leave](https://github.com/Blade2021/Sherlock/wiki/Commands#leave)  
  
[Moderator Commands](https://github.com/Blade2021/Sherlock/wiki/Commands#moderation-commands)  
1. [Muting](https://github.com/Blade2021/Sherlock/wiki/Commands#muting)  
1. [Timed events](https://github.com/Blade2021/Sherlock/wiki/Commands#timed-events)  
1. [Infractions](https://github.com/Blade2021/Sherlock/wiki/Commands#infractions)  
1. [Channel Cooldowns](https://github.com/Blade2021/Sherlock/wiki/Commands#channel-cooldown-features)  
1. [Auto Roles](https://github.com/Blade2021/Sherlock/wiki/Commands/#auto-roles)  

[Public Commands](https://github.com/Blade2021/Sherlock/wiki/Commands#public-commands)

## By default, Sherlock's Prefix is set to !sl_ 
**Please use the appropriate command below to change it.**

# GUILD SETTINGS
**Currently ALL guild settings are still restricted to administrators only!**  

### Log Channel
The log channel is an essential part of Sherlock as this defines the channel that Sherlock will notify and log events.  By default this is set to null, Please set the channel using the slash command provided.

It helps you get notifications like this:  
![Log Channel Example](https://i.imgur.com/55Bnfvg.png)

	/guildsetting logging set [Text Channel]   

### Prefix Change - Default !
Change the prefix to anything you wish.  **Spaces are not accepted.**  

	/guildsetting bot-prefix set &  

This will set the prefix to &


### Self Roles
Self roles allow you to create a trigger that will toggle a role for a user when they use your trigger.  Example: I want to create a role called Smarties that will get applied when people type "!school".  This is easily done by assigning "school" to the Smarties's role ID.

Syntax Example:  

	/selfrole add School 386701951662030858  
	/selfrole remove School - This will remove the role from the assignable roles 
	/selfrole list - Get a list of self assignable roles.

### Word Filtering
The word filtering option of the bot allows admins to set/remove words that will trigger a warning to a user in chat when the word is used.  After the warning is sent, the user will have 60 seconds to edit the inappropriate word out of the message or it will be deleted automatically.  

	/filter add  
	/filter remove  
	/filter list   

### Moderator Role Assignment
Sherlock supports customizable mod roles.  This allows you to designate what roles will have access to any assortment of commands as you wish.  This 
 is made possible using the binary system.  

**You are simply going to take the sum of all permissions you want to give to a role.**  

	/moderator add[Role] [Permission Value] - Designate a new role as a mod role with permissions.  
	/moderator remove [Role] - Remove a mod role.  
	/moderator list - Get a list of current mod roles.  


### Leave
If you would like Sherlock to leave your guild, just type the command below.  All guild related data will be removed upon leaving so please take this into consideration.  

	!leave


***

# MODERATION COMMANDS
By default all of these commands are set to server administrators only.  The commands below CAN be allowed to any role you define using the permission system above.

### Auto Roles
**Permission: 32**  
Auto roles are roles that are given to a user automatically when they join a server.  All members that are currently in the server before Sherlock joined will be ignored.

	!addAutoRole RoleID  
	!removeAutoRole RoleID  
	!getAutoRoles  

# Public Commands

	/commands - Get a list of all commands that you have access too on a particular server.
	!topic - Post the channel's topic into chat.  
	!info - Get a brief amount of info about the BoT.  