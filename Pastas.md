## Creating a Pasta
You can create a pasta using `!modpasta create <JSON>`, where `<JSON>` is a code block containing the following data:
```jsonc
{
    "alias": "", // alias used to view and manage the pasta (required)
    "message": "", // content of the message (required unless "embed" is specified)
    "embed": {} // embed constructor (required, unless "message" is specified)
}
```
In order to create the embed object, visit https://leovoel.github.io/embed-visualizer/. \
Additionally, you can use the `files: [""]` property for attaching files.

## Reading a Pasta
You can display the raw JSON data of a pasta using `!modpasta read <alias>`.

## Updating a Pasta
You can update a pasta using `!modpasta update <alias> <path> <JSONValue>`, where `<path>` is the path to the object or value which you want to replace (separated using dots, e.g. `embed.author.name`) and `JSONValue` is the new value (must be valid JSON).

## Deleting a Pasta
You can delete a pasta using `!modpasta delete <alias>`.