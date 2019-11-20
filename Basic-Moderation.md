**Purge Command:**
First, the purge command checks to see if the n!purge is called. If this is the case, the bot will then try to delete the amount of messages specified by the user. If this throws an exception, the bot will check what type of exception it is and respond with the correct syntax accordingly. In this case, the bot will check for an “java.lang.IllegalArgumentException: Message Retrieval” to be thrown. This will tell the user that they need to select between 1-100 messages to delete. If another exception is thrown, the bot will respond by telling the user that they can only delete messages that aren't older than 2 weeks.

**Mute Command (With AND Without Timer):**
First, the mute command checks to see if n!mute is called. If this is true then it will check if the user’s argument is between words or numbers long. If this is false then the bot will check to see if the argument is 3 word/numbers long if this is true, the bot will mute the tagged user 
(ex: “@medalbot#1237”) for a specified amount of time in seconds (ex: “n!mute @medalbot#1237 37”). This will mute medalbot for exactly 37 seconds then automatically unmute him. If the length of the argument is between 1 and 3, then the bot will check if the tagged user is muted or unmuted. If the user is muted, the bot will unmute him else it will assign him a role that cannot talk in channels.


