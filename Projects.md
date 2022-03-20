Projects are text channels linked to things like shader packs, resource packs or useful tools. They can have one or multiple owners who can manage the channel and notify/ping users about updates or announcements.

## Project Notifications
You can toggle notifications about a project by using the commands `/subscribe` and `/unsubscribe` in any channel. If no argument is provided, you will subscribe to/unsubscribe from the current channel's project.

# For Project Owners
## Send Project Notifications
You can ping users that want to receive notifications about your project using the command `/project ping`.

## Mute Users
You can mute and unmute other users for an indefinite amount of time with the commands `/project mute` and `/project unmute`. This will stop them from writing messages and adding reactions in your channel.

## Change the Name or Description
You can edit the description of your project channel using the command `/project description`. The channel name is also editable using `/project name`. If the channel does not get repositioned correctly, please contact an admin. Note that due to Discord's API limits, changing the name or description more than twice per 10 minutes will cause the change to appear after a few more minutes have passed.

#### Why don't you just give Project Owners the Permission to manage their Channel?
We have stopped giving this permission to new project owners because some have used it to delete their channel, which led to unsolvable situations in which there was no way for us to find out what happened. This is not done to prevent people from removing their channel, but for making moderation during these kinds of situations possible. If you want your channel to be removed, please contact an admin.

## Pin Messages
You pin messages by reacting with :pushpin:. If the message is already pinned, it will be unpinned instead.

## Banners
Every day at 00:00 UTC, the server banner will rotate to a new image submitted by project owners. The bot will always pick the least recent image or randomly choose between projects who have not had their banner image picked before.
You can set or remove your image submission (PNG/JPEG/WebP) using `/project banner set` and `/project banner remove`. The image should show off your work and can contain details about your shader or resource pack. The standard banner recommendations apply, i.e. the image should be at least 960x540 and have an aspect ratio of 16:9 - if the image does not meet those specifications, then it will be cut automatically. You can also specify if a label should be added to the bottom left of the image while using the command. If set to true, the bot will add your channel name or whatever you specified in the `label_text` argument. This feature requires a level 2 boost.

## Webhooks
You can generate a secret key and print available endpoints using `/project webhook`. If you accidentally leak your secret key, you must regenerate it as soon as possible by running the same command again. 

### Release Endpoint
Webhooks received on this endpoint trigger release notifications and ping all subscribers. At the moment, only webhooks sent by GitHub release events are integrated. Other webhooks trigger a generic notification message. If you want another service to be supported, feel free to create an issue.

### Example Setup (GitHub Releases)
1. Run `/project webhook` in your project channel.
2. Create a new webhook in your repository settings.
3. Enter the "Release Endpoint" URL into the "Payload URL" field.
4. Set the content type to `application/json`.
5. Enter your secret key into the "Secret" field.
6. Pick "Let me select individual events." and check releases. Keep in mind that every event which you select will ping your subscribers.