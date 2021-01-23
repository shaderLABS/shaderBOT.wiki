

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

## Moderation Logs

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