# Inviting the BoT
**Currently, We only test commands and functions with Admin Permission enabled on the BoT.** Using the BoT without admin permissions may give different results.  All bugs should be reported accordingly here on github.  
With Admin Permission: [BoT Invite Link](https://discord.com/api/oauth2/authorize?client_id=758855978853859340&permissions=8&scope=bot)  
Without Admin Permission: [BoT Invite Link](https://discord.com/api/oauth2/authorize?client_id=758855978853859340&permissions=2111831159&scope=bot)  

# Setting up the BoT
There are a few commands to get the BoT configured for your server.  

### 1. Set your prefix. 
You can set your prefix using the !setPrefix command.  This can be anything you wish, **excluding SPACES**!  

    !setPrefix &

### 2. Set your log channel 
With Sherlock, we like to provide feedback on some of the actions that are being taken back to you via a text channel.  If a log channel is not set, 
    You will miss out on notifications. To set a log channel, Use the !logChannel followed by mentioning or pasting the channel's ID number.  
    
**Example:**   

    !logChannel #ExampleLogChannel
    !logChannel 1234567891011121314


### 3. Set your blacklisted words 
    Setting your blacklisted words lets Sherlock know what words you want to keep out of your server.  We allow each server owner to provide their own list so that each server is moderated at their own level.  

To set your blacklisted words, Use the command:

    !lfAdd

Alternatively, To remove a blacklisted word(s), Use the command  

    !lfRemove  

_lfAdd stands for Language Filter Add, and lfRemove stands for Language Filter Remove_

### 4. Setting Embed Filter Level

The embed Filter level is the last configuration settings.  This setting allows Sherlock to monitor the amount of messages to know if it should surpress an embed or not.  If set to 1, it will check the last 10 messages when an embed is pasted, if more then 2 messages within the 10 message queue already have embeds (excluding bots), it will automatically suppress the new embedded message. This value can be set from 0 to 3.  

    0 - Disabling the filter, 1 - 10 message queue, 2 - 20 message queue, 3 - 30 message queue.   
    !embedFilter 0

### 5. Welcome Messages (OPTIONAL)
As of 0.0.4, Sherlock now supports join messages.  These can be sent via a channel on the guild server or sent to the user's direct messages (assuming they allow it via privacy settings).  One way Sherlock takes it to the next level is by setting a timeout for the message to be automatically deleted.  This helps reduce spam and keep the channel nice and clean.  By default the welcome functions are turned off.  Please use the commmands below to enable it.

First and foremost, set your welcome message.
    
    !welcomeMessage Hey {user.mention}, Welcome to the {guild.name} server! - This will automatically place the user's name and server name in the fields.  

Now we want to set our welcome method to appropriate setting.  
    
    !welcomeMethod 2 - Setting the method to 2, will tell Sherlock to post the welcome in the server.

The welcome channel will automatically use the default channel that is set in the server settings.  This can be overriden using the !welcomeChannel followed by the ID or mentioning the channel.

Finally we set our timeout to 60 seconds,

    !welcomeTimeout [Integer] - Set the amount of seconds to wait before the welcome message is deleted.


### 6. Moderator Roles (OPTIONAL)
Sherlock supports customizable mod roles.  This allows you to designate what roles will have access to any assortment of commands as you wish.  We do this using the binary system.  

Mute - 1  
Infraction System - 2  
Channel Cooldown - 4  
Archive/Retrieve Channel - 8  

To give a mod access to mute and cooldown but not infractions, you would set your value to 5.  
To give them only access to mute, you would set your value to 1.  
To set your permissions to all, you would set it to 7.  

**You are simply going to take the sum of all permissions you want to give to a role.**  

    !addModRole [Role ID] [Permission Value] - Designate a new role as a mod role with permissions.  
    !removeModRole [Role ID] - Remove a mod role.  
    !updateModRole [Role ID] [Permission Value] - Update an existing mod role  
    !getModRoles - Get a list of current mod roles.  

### 7. Channel Archive Category (Optional)
Channel archiving can be done on the fly with Sherlock.  Simply set the category using the ID or Name then use the appropriate commands to send channel(s) to or from the archive category.

    !setArchiveCat [Category ID] - Designate a category as the archive category for storing stale channels.
    !setARchiveCat [Category Name] - Designate a archive category using the category's name.
    !archiveChannel [Mentioned Channel(s)] - Put a channel into the archive category.
    !retrieveChannel [Mentioned Channel(s)] - Pull a channel from the archive and place back into original category if available.


### Currently ALL guild settings are still restricted to administrators only!

## All done 🥇 

_Please remember to issue a github issue for all feature requests and bug reports.  - Blade2021_