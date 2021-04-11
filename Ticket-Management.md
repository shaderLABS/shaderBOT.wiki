Staff can manage tickets in any channel using the sub-commands of `!modticket`/`!mticket`.

| Sub-Command                                     | Description                                            |
|-------------------------------------------------|--------------------------------------------------------|
| `open <ticketID\|ticketTitle>`                  | Opens a closed ticket.                                 |
| `close <ticketID\|ticketTitle\|#ticketChannel>`  | Closes an open ticket.                                 |
| `delete <ticketID\|ticketTitle\|#ticketChannel>` | Permanently deletes a ticket.                          |
| `purgeuser <@user\|userID\|username>`           | Permanently deletes all tickets by the specified user. |

Deleting the channel of a ticket will automatically close it.

## Comments
Nobody but the original author can edit comments. However, staff can delete them by reacting with :x: (preferred way) or by deleting the message.

## Commands
At the moment, only `!purge` can be used in ticket channels, others will be simply deleted.