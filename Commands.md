To give the bot a command, your Slack message must be a ping followed by any of these commands:

* `status` - tells you if the bot is online or not.
* `upgrade` - pulls new updates from the repository and restarts the bot.
* `restart` - restarts the bot.
* `signup rules list` - lists all current signup rules.
* `signup rules show <name>` - displays information about the rule `<name>`.
* `signup rules remove <name>` - removes rule `<name>`
* `signup rules add <name> if <condition> then <actions>`
  Creates a new rule `<name>`. When a user signs up, if `<condition>` is true then `<actions>` will be taken.

  `<condition>` can be any of these:

  - `ip equals <ip>`
  - `print equals <print>`
  - `email contains <substring>` (case-insensitive)
  - `username contains <substring>` (case-insensitive)
  - `username regex <regex>`
  - `useragent length-lte <length: integer>` (user agent length <= a given number)

  `<actions>` has the form `action1+action2+...` and these are valid actions:

  - `shadowban`
  - `engine`
  - `boost`
  - `ipban`
  - `close`
  - `panic` (enables Chat Panic)
  - `notify` (posts a message in Slack)

Need anything that's not available? Ping me on Slack and I'll look into adding it.