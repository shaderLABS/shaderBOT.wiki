Projects can be managed by using the sub-commands of `modproject`/`mproject`.

## Creating Projects
`!modproject setup <@user|userID|username> [...]` \
This will initialize the current channel as a project channel. One or more project owners must be specified.

## Changing Project Owners
`!modproject owners <@user|userID|username> [...]` \
This will change the owners of the current project channel.

## Deleting Projects
`!modproject delete` \
This will delete the project associated with the current channel, as well as everything related to it (e.g. the role used for notifications). This does not delete the channel. Deleting the channel has the same effect, but this is the preferred way.