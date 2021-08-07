Projects are text channels linked to things like shader packs, resource packs or useful tools. They can have one or multiple owners who can manage the channel and related tickets as well as notify/ping users about updates or announcements.

## Project Notifications
You can toggle notifications about a project by using the commands `!subscribe <#project>` and `!unsubscribe <#project>` in the bot channel. This command does not work in any other channels, e.g. the channel of the project.

# For Project Owners
## Send Project Notifications
You can ping users that want to receive notifications about your project using the command `!project ping`.

## Mute Users
You can mute and unmute other users for an indefinite amount of time with the commands `!project mute <@user|userID|username>` and `!project unmute <@user|userID|username>`. This will stop them from writing messages and adding reactions in your channel and any related ticket channels.

## External Issue Tracker
You can use the command `!project tracker [issueTrackerURL]` for setting an URL to an external issue tracker (or removing it, if no arguments are provided). This disables the inbuilt one for your project and redirects users (using the provided URL) when they try to create a ticket. 

## Change the Name or Description
You can edit the description of your project channel using the command `!project description <description>`. The channel name is also editable using `!project name <name>`. If the channel does not get repositioned correctly, please contact an admin. Note that due to Discord's API limits, changing the name or description more than twice per 10 minutes will cause the change to appear after a few more minutes have passed.

#### Why don't you just give Project Owners the Permission to manage their Channel?
We have stopped giving this permission to new project owners because some have used it to delete their channel, which led to unsolvable situations in which there was no way for us to find out what happened. This is not done to prevent people from removing their channel, but for making moderation during these kinds of situations possible. If you want your channel to be removed, please contact an admin.

## Pin Messages
You pin messages by reacting with :pushpin:. If the message is already pinned, it will be unpinned instead.

## Managing Tickets that refer to your Project
You can open and close tickets referring to your project from anyone using the regular `!ticket open <ticketID|ticketTitle>` and `!ticket close <ticketID|ticketTitle>` commands in the bot channel. Please refer to [Tickets](Tickets) for more information.