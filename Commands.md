# Assignable Roles
Assignable roles allow you to create a trigger that will toggle a role to a user when triggered.  Example: I want to create a role called Smarties that will get applied when people type "!school".  This is easily done by assigning "school" to the Smarties's role ID.

Syntax Example:  
**!assign School 386701951662030858**

# Muting
By default, when Sherlock is brought into a server, it automatically creates a special role called Mute.  This role is then applied to all channels (voice and text) to disallow a user to type, or speak in these channels.  This allows you to mute a user, removing their ability to type/speak in a channel without hindering their reading ability.  Sherlock is autonomous as it applies this role to all new channels and categories that are made.  No need to worry if your junior admin applied the mute role correctly to a new channel.

**!mute @name**  
**!mute 386701951662030858**  

# Timed Events
Timed events pretty much speak for themselves.  If you want to mute/ban someone for a certain amount of time without having to remember to unban them or unmute them.  Just apply the time flag to the command.

**!mute @name -t 20h**  
**!mute 386701951662030858 -t 20m**  

# Infractions
Infractions are like keeping track of penalties against bad users.  An admin can flag a user with an infraction for being disrespectful which then other admins can check later if the user is causing more trouble. 

**!infract @user Being disrespectful**  

# Language Filtering
The language filtering option of the bot allows admins to set/remove words that will trigger a warning to a user in chat when the word is used.  After the warning is sent, the user will have 60 seconds to edit the inappropriate language out of the message or it will be deleted automatically.  
**!lfadd**  
**!lfremove**  
**!lflist**  