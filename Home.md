# General Information

You can get a list of all commands (including short descriptions) that you are allowed to execute by using `!help`.

## Command Notation
| Notation             | Meaning                                 |
|----------------------|-----------------------------------------|
| \<argument\>         | required argument                       |
| [argument]           | optional argument                       |
| argument1\|argument2 | multiple possible arguments             |
| "text"               | argument with a fixed value             |
| [...]                | last argument can be chained infinitely |

## Arguments with Spaces
An argument usually ends after a space, except if it's the last or only argument of a command. In order to include spaces and prevent the desired argument from getting split into multiple arguments, you can wrap it in double quotes.

## Warnings
There are two types: normal and severe warnings. The difference between them is how long they take to expire - normal warnings will expire after two weeks, severe ones after two months. When a user receives a new warning while still having active ones, the time needed for all of them to expire will be added (regardless of how much time has passed, e.g. a severe warning will always add two months).

### View Warnings
You can view *your own* warnings with the following command: `!warn list ["expired"]` \
It will only display expired warnings if the "expired" keyword is used.

## Time Notation
Time arguments consist of one or multiple units that are chained together, e.g. `20min10s`, `1a`. \
They must not exceed [JavaScript's range of timestamps](https://262.ecma-international.org/5.1/#sec-15.9.1.1) and support the following units: `a`, `mo`, `d`, `h`, `min`, `s`