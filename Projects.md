Projects are text channels linked to things like shaderpacks, resource packs or useful tools. They can have one or multiple owners who can manage the channel and tickets related to their project as well as notify/ping users about updates or announcements.

## Project Notifications
You can toggle notifications about a project by using the command `!project notify <#project>` in the management channel. This command does not work in any other channels, e.g. the channel of the project.

# For Project Owners
## Send Project Notifications
You can ping users that want to receive notifications about your project using the command `!project ping`. Please refrain from using this command excessively.

## Change the Name or Description
You can edit the description of your project channel using the command `!project description <description>`. Note that due to Discord's API limits, changing the description more than twice per 10 minutes will cause the change to appear after a few more minutes have passed. There is currently no automated way to change the name of your channel, because it might require your channel to get moved around. Please contact a Staff member to change the name for you. This might change in the future.
#### Why don't you just give Project Owners the Permission to manage their Channel?
We have stopped giving this permission to new project owners because some have used it to delete their channel, which caused a lot of unsolvable drama. Because the channels were deleted, there was no way for us to find out what happened. This is not done to prevent people from removing their channel, but for making moderation during these situations possible. If you want your channel to be removed, please contact an admin.

## Managing Tickets that refer to your Project
You may open and close tickets referring to your project from anyone using the regular `!ticket open <ticketID|ticketTitle>` and `!ticket close <ticketID|ticketTitle>` commands in the management channel. Please refer to [Tickets](Tickets) for more information.