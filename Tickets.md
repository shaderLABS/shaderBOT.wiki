## What are Tickets?
Tickets are a way of receiving help as well as letting developers and artists know about issues/bugs and providing constructive feedback. They are similar to forum posts and GitHub issues in terms of their functionality and the things you should be aware of when using them. Everything related to managing tickets can only be done in the ticket management channel.

## How do I create a Ticket?
You can create tickets using the `!ticket create` command. The bot will proceed to ask for information about the title and description you want your ticket to have and the project it's related to. You can upload attachments while providing these pieces of information at any point, which means that a maximum of 3 attachments can be uploaded in total. Note that you can not use any files that are larger than the current upload limit of the server (i.e. 8MB when the boost level is smaller than 2).

| Property    | Requirements                                                  |
|-------------|---------------------------------------------------------------|
| Title       | 2 - 32 characters; must be unique                             |
| Project     | must mention a valid project                                  |
| Description | < 1024 characters; can only be empty if there are attachments |

## How do I create a Comment?
You can create comments by simply sending a message inside of a ticket channel. The length is not limited, but Discord's character limit does of course apply. Similarly to the ticket creation process, you can upload attachments that do not exceed the server's upload limit. You should not post multiple comments one after another, but rather edit your previous comment if possible (like in most forums).

## How do I edit a Ticket or a Comment?
You can edit tickets and comments by reacting with :pencil2: to the respective message. The bot will mention you in the ticket management channel. If you want to edit a ticket, the bot will ask you if you want to edit the title or the description. After that, you can enter the new title/description that the current one will be replaced with. If you want to edit a comment, the bot will only ask you to enter the new message. The abovementioned requirements and limits apply. You can not edit or add attachments. Neither Staff and Moderators nor project owners can edit any content of other users. Editing the title or description of tickets more than twice per 10 minutes may cause the name and description of the channel to stay outdated until another 10 minutes have passed due to Discord's API limits.

## How do I delete a Comment?
You can delete comments by reacting with :x: to the respective message.

## How do I close/open a Ticket?
You can open and close tickets by using the commands `!ticket open <ticketID|ticketTitle>` or `!ticket close <ticketID|ticketTitle>` in the ticket management channel. This action can be performed by the author of the ticket, by the owner(s) of the project the ticket is related to and by Staff/Moderators. Opening a ticket can take a while depending on the amount of comments. Closing a ticket deletes its channel, but does not delete the ticket itself.

## How do I delete a Ticket?
Only Staff and Moderators can delete tickets, mainly for moderation purposes. If you feel like your ticket should be permanently deleted, feel free to contact them.