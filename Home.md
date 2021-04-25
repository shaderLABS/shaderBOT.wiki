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
An argument usually ends after a space, except if it's the last or only argument of a command. In order to include spaces and prevent the desired argument from getting split into multiple arguments, you can put `^` around it. If you want or need this character in an argument, you can escape it (`\^`).

## Warnings
Warnings have severity levels ranging from 0 to 3. If you have too many warnings, you will get automatically punished (i.e. muted, temporarily banned or permanently banned). Warnings do not expire, but their influence on these punishments will decrease over time. The higher their severity level is, the longer they will take to decay and the more they will contribute to the punishment system. Severity level 0 warnings do not have any influence on this system, but receiving one may still cause automatic punishment if you have too many existing warnings.

### View Warnings
You can make the bot DM you *your own* warnings by using the following command: `!warn list`

## Time Notation
Time arguments consist of one or multiple units that are chained together, e.g. `20min10s`, `1a`, `"1 minute 30 seconds"`. \
They must not exceed [JavaScript's range of timestamps](https://262.ecma-international.org/5.1/#sec-15.9.1.1) and support the following units: `a`/`y`/`year`/`years`, `mo`/`month`/`months`, `w`/`week`/`weeks`, `d`/`day`/`days`, `h`/`hour`/`hours`, `min`/`mins`/`minute`/`minutes`, `s`/`sec`/`secs`/`second`/`seconds`

## Pastas
A pasta is a short snippet that contains information. It can be viewed by using `!pasta <alias>`. The bot will send the closest match, as long as it matches the correct alias at least 50%. In order to list all available pastas, use `!pasta`.