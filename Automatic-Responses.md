## Creating an Automatic Response
You can create an automatic response using `!autoresponse create <JSON>`, where `<JSON>` is a code block containing the following data:
```jsonc
{
    "alias": "", // name that will be used to reference the automatic response (required)
    "regex": "", // regex that will trigger the automatic response if it matches the message content (required)
    "flags": "", // regex flags, e.g. "i" for case insensitivity (optional)
    "message": "", // content of the message (required unless "embed" is specified)
    "embed": {}, // embed constructor (required, unless "message" is specified)
    "attachments": [""], // attachment URLs (optional)
    "directMessage": false, // if true, the bot will send the message as a DM or in the bot channel if the DM fails (optional, false by default)
    "deleteAfter": 10, // seconds after which the auto response message will be deleted (optional)
    "maxMemberDuration": 100, // if specified, users that have been a member of the server for a bigger amount of time than the one specified (in seconds) will not be able to trigger the automatic response (optional)
    "cooldown": 10 // the response cooldown in seconds (optional)
}
```
In order to create the embed object, visit https://leovoel.github.io/embed-visualizer/. \
When specifying the regular expression, make sure to escape every backslash (`\\`) because JavaScript consumes them by default. Every instance of `{user}` in the embed and message will be replaced with a mention of the user that triggered the automatic response.

## Reading/Listing Automatic Responses
You can display the raw JSON data of an automatic response using `!autoresponse read [alias]`. If you don't specify the `[alias]` argument, the bot will send a list of all automatic responses instead.

## Updating an Automatic Response
You can update an automatic response using `!autoresponse update <alias> <path> <JSONValue>`, where `<path>` is the path to the object or value which you want to replace (separated using dots, e.g. `embed.author.name`) and `JSONValue` is the new value (must be valid JSON).

## Deleting an Automatic Response
You can delete an automatic response using `!autoresponse delete <alias>`.