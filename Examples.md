_This page is currently a stub. I would like to add more to this page, but I'm not sure what else to add! If you have any ideas, please [contact me.](https://github.com/longbow122/learnerForYAML/wiki#suggestions-and-improvements)_

# Minecraft-specific examples
So, after all that reading, it's time you finally saw how this can be applied to your server. Why through configuration files of course! Hasn't this been what this wiki page is all about?

Most servers owners don't like large configuration files, as they'll normally be the ones that take the longest to configure and thus, mean more work. It's actually quite the opposite. The more configuration options you have, the more control over the plugin you get! Take a look at [ChatManager's configuration file.](https://github.com/H1DD3NxN1NJA/ChatManager/blob/master/Files/config.yml) I'll be referencing examples from this to show how large configuration files with good YAML practice can help.

Take a look at the first section of the configuration file:

    Chat:
    
      #Block advertising in chat.
      Enable: true
  
      #Should the anti advertising checker be more sensitive? This may cause false positives.
      Increase_Sensitivity: false

      #Should staff get notified when a player advertises in chat?
      Notify_Staff: true
  
      #Should a command be executed to the player that advertises?
      Execute_Command: false

      #The command that is executed when a player advertises.
      #Set this section to Executed_Command: '' to disable
      Executed_Command: 'kick {player} Please do not advertise in chat'

      #Every time a player advertises in chat, their message will be logged in the Advertisements.txt file.
      Log_Advertisers: true
The developer of this plugin has followed excellent YAML practice when writing this configuration file and has even made it nice and easy to read! Let's break this file down, to see what he's doing to help you:

* Clear, concise section and key naming. This will help you a ton due to the fact that with this simple key and section naming, you may not even need the comments to know what each option does.
* Short, informative comments. These explain what each key does in easy to read sentences. Very useful, makes choices of what to change much easier.
* Whitespacing/newlines. These simply keep everything separated. While it does mean more scrolling, it can also mean certain keys are easier to find, and comments and keys are much easier to read. Makes configuration much easier in the long run.

When it comes to configuration files, this is a prime example of one that is easy to edit, and to read. Perfect for server owners and admins!