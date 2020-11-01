# Common Errors
This page will contain common errors that Sherlock will send out.  If you feel like you've encountered a bug, we ask that you please submit a bug report here on github and we will respond accordingly.

### You are not authorized to use that command
This one kinda speaks for itself.  The user trying to invoke the command does not have the necessary permission level on discord or permission override configured with Sherlock.

### What in tarnation is that>?
This happens when Sherlock is expecting a number either integer or long, but found a string of characters instead.  Please check the command syntax for whatever command you are trying to invoke.

### I could not find a role associated with that ID.
You are trying to add a role that does not exist.  

### Role Assignment Deleted
You deleted a role that had assignments to it.  For instance, if you have a role ( Shark ) that is attached to the command ( !jaws ).  When you delete the role ( Shark ), Sherlock will automatically remove the command ( !jaws ) **IF** it is not used for other roles.