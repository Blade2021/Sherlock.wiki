# Inviting the BoT
All bugs should be reported accordingly here on github.  
With Admin Permission: [BoT Invite Link](https://discord.com/api/oauth2/authorize?client_id=758855978853859340&permissions=8&scope=bot%20applications.commands)  

# Setting up the BoT
There are a few commands to get the BoT configured for your server.  

### 1. Set your prefix. 
You can set your prefix using the !setPrefix command.  This can be anything you wish, **excluding SPACES**!  

    /guildsetting bot-prefix &

### 2. Set your log channel 
With Sherlock, we like to provide feedback on some of the actions that are being taken back to you via a text channel.  If a log channel is not set, 
    You will miss out on notifications. To set a log channel, Use the !logChannel followed by mentioning or pasting the channel's ID number.  
    
**Example:**   

    /guildsetting logging set (channel)


### 3. Set your blacklisted words 
    Setting your blacklisted words lets Sherlock know what words you want to keep out of your server.  We allow each server owner to provide their own list so that each server is moderated at their own level.  

To set your blacklisted words, Use the command:

    /guildsetting filter add (word)

Alternatively, To remove a blacklisted word(s), Use the command  

    /guildsetting filter remove (word)

### Currently ALL guild settings are still restricted to administrators only!

## All done 🥇 

_Please remember to issue a github issue for all feature requests and bug reports.  - Blade2021_