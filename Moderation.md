## Mute
`!mute <@user|userID|username> <time> [reason]` \
The argument [`<time>`](General-Information#time-notation) must not be smaller than 10 seconds.

## Ban
### Permanent Ban
`!ban <@user|userID|username> ["delete"] [reason]` \
If the "delete" keyword is used, all messages from the user that are not older than 7 days will be deleted. 

### Temporary Ban
`!tempban <@user|userID|username> <time> ["delete"] [reason]` \
The argument [`<time>`](General-Information#time-notation) must not be smaller than 10 seconds. If the "delete" keyword is used, all messages from the user that are not older than 7 days will be deleted. 

## Note
| Command                                         | Description                                   |
|-------------------------------------------------|-----------------------------------------------|
| `!note add <@user\|userID\|username> <content>` | Adds a note to the specified user.            |
| `!note delete <uuid>`                           | Removes the note that has the specified UUID. |
| `!note list <@user\|userID\|username>`          | Lists all notes of the specified user.        |

## Warnings
There are two types: normal and severe warnings. The difference between them is how long they take to expire - normal warnings will expire after two weeks, severe ones after two months. When a user receives a new warning while still having active ones, the time needed for all of them to expire will be added (regardless of how much time has passed, e.g. a severe warning will always add two months).

### Listing Warnings
`!warn list <uuid | <@user|userID|username> ["expired"]` \
Lists a specific warning or all warnings of the specified user. It will only display expired warnings if the "expired" keyword is used.

### Creating Warnings
`!warn create <"normal"|"severe"> <@user|userID|username> [reason]`

### Editing Warnings
Please refer to the "[Editing](User-Moderation#editing)" section.

### Deleting Warnings
`!warn delete <uuid|reason>`

## Moderation Logs
`!modlogs <@user|userID|username>` / `!mlogs <@user|userID|username>` / `!logs <@user|userID|username>` \
This command lists *everything* about the specified user: warnings, expired warnings, punishments (e.g. ban/kick/mute), past punishments and notes.

## Editing
Every entry of features like notes, bans or mutes can be edited using `!edit`. \
You can use the UUID or reference a user. The latter will use the user's latest entry in that category, e.g. the latest warning.
| Sub-Command    | Short Form | Arguments                                                |
|----------------|------------|----------------------------------------------------------|
| `banduration`  | `bd`       | `<uuid\|<@user\|userID\|username>> <time>`               |
| `banreason`    | `br`       | `<uuid\|<@user\|userID\|username>> <content>`            |
| `kick`         | `k`        | `<uuid\|<@user\|userID\|username>> <content>`            |
| `muteduration` | `md`       | `<uuid\|<@user\|userID\|username>> <time>`               |
| `mutereason`   | `mr`       | `<uuid\|<@user\|userID\|username>> <content>`            |
| `note`         | `n`        | `<uuid\|<@user\|userID\|username>> <content>`            |
| `warnreason`   | `wr`       | `<uuid\|<@user\|userID\|username>> <content>`            |
| `warnseverity` | `ws`       | `<uuid\|<@user\|userID\|username>> <"normal"\|"severe">` |

## Purging Messages
`!purge <amount>` \
Due to Discord's API limits, you can only purge up to 100 messages at a time that are less than two weeks old.

## Additional Information
Please refrain from manually banning or kicking users, as the bot could miss it. This is due to the fact that it has to fetch the audit log in order to find out the executor and reason. The entry containing these details gets created *after* the ban/kick event is triggered. To circumvent this, the bot just waits a second. The Discord API is garbage in this aspect.

Mute evasion (i.e. rejoining the server in order to get rid of the mute role) is effectively impossible and attempts will be logged.