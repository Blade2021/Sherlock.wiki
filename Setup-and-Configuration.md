# Inviting the BoT
**Currently, We only test commands and functions with Admin Permission enabled on the BoT.** Using the BoT without admin permissions may give different results.  All bugs should be reported accordingly here on github.  
With Admin Permission: [BoT Invite Link](https://discord.com/api/oauth2/authorize?client_id=758855978853859340&permissions=8&scope=bot)  
Without Admin Permission: [BoT Invite Link](https://discord.com/api/oauth2/authorize?client_id=758855978853859340&permissions=2111831159&scope=bot)  

# Setting up the BoT
There are a few commands to get the BoT configured for your server.  

**1. Set your prefix.**  
You can set your prefix using the !setPrefix command.  This can be anything you wish, excluding SPACES!  

    !setPrefix &

**2. Set your log channel**  
With Sherlock, we like to provide feedback on some of the actions that are being taken back to you via a text channel.  If a log channel is not set, 
    You will miss out on notifications. To set a log channel, Use the !logChannel followed by mentioning or pasting the channel's ID number.  
    
**Example:**   

    !logChannel #ExampleLogChannel
    !logChannel 1234567891011121314


**3. Set your blacklisted words**  
    Setting your blacklisted words lets Sherlock know what words you want to keep out of your server.  We allow each server owner to provide their own list so that each server is moderated at their own level.  

To set your blacklisted words, Use the command:

    !lfAdd

Alternatively, To remove a blacklisted word(s), Use the command  

    !lfRemove  

_lfAdd stands for Language Filter Add, and lfRemove stands for Language Filter Remove_

**4. Setting Embed Filter Level**  
Finally the embed Filter level is the last configuration settings.  This setting allows Sherlock to monitor the amount of messages to know if it should surpress an embed or not.  If set to 1, it will check the last 10 messages when an embed is pasted, if more then 2 messages within the 10 message queue already have embeds (excluding bots), it will automatically suppress the new embedded message. This value can be set from 0 to 3.  

    0 - Disabling the filter, 1 - 10 message queue, 2 - 20 message queue, 3 - 30 message queue.   
    !embedFilter 0


All done 🥇 

_Please remember to issue a github issue for all feature requests and bug reports.  - Blade2021_