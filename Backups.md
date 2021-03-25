Backups are used for retrieving information that might be needed for moderation after a channel has been deleted. They are temporarily stored as encrypted text files on the server.

### Creating Backups
If a non-ticket channel gets deleted, the bot will automatically encrypt and save the cached messages of that channel. This behavior can also be manually triggered using the `!backup create [text_channel] [limit]` command, where `[limit]` is the amount of messages to fetch and backup.

### Listing Backups
`!backup list` will send a list of all encrypted backups (and their indices) that exist in the file system.

### Viewing Backups
`!backup list <index>` will decrypt the selected backup and send it as a text file into the current channel.

### Deleting Backups
All backups will be automatically deleted after 28 days.