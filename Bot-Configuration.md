Admins can configure the bot on the fly by using the sub-commands of `!config`.

## View Configuration
`!config list` \
This will display the current content of the configuration file (JSON).

## Edit Configuration
`!config set <path> <JSONValue>` \
The `<path>` argument is used to reference the value that you want to edit. In order to reference nested values, you can use the dot character.

Example:
```JSON
{
  "logging": {
    "channelID": "743955581160783933"
  }
}
```
In order to reference `channelID`, the following `<path>` argument has to be used: `logging.channelID`

The `<JSONValue>` argument must be valid JSON and will be used as a replacement of the current value. \
Following the example from above, the full command to change `channelID` would be `!config set logging.channelID \"743955581160783934\"`. The double quotes **must** be escaped - otherwise, they would be [removed by the parser](Home#arguments-with-spaces), making it an invalid JSON value.