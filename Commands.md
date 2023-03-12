To give the bot a command, your Zulip message must be a ping followed by any of these commands:

* `status` - tells you if the bot is online or not.
* `upgrade` - (currently broken) pulls new updates from the repository and restarts the bot.
* `restart` - (currently broken) restarts the bot.
* `signup rules list` - lists all current signup rules.
* `signup rules show <name>` - displays information about the rule `<name>`.
* `signup rules remove <name>` - removes rule `<name>`
* `signup rules renew <name> <duration>` - renews rule `<name>` for `<duratio>`, overwriting existing expiry date (if any).
* `signup rules add <name> if <condition> then <actions> [noexpiry]`
  Creates a new rule `<name>`. When a user signs up, if `<condition>` is true then `<actions>` will be taken. Optionally include `noexpiry` flag to prevent rule from expiring after six months.
* `signup rules add <name> if_susp_ip <condition> then <actions>`
  Same as previous one, but only if lichess finds the user's IP to be suspicious (proxies, blacklists, etc)

  `<condition>` can be any of these:

  - `ip equals <ip>`
  - ~`print equals <print>`~ Use lichess print ban instead
  - `email contains <substring>` (case-insensitive)
  - `email regex <regex>`
  - `username contains <substring>` (case-insensitive)
  - `username regex <regex>`
  - `useragent length-lte <length: integer>` (user agent length <= a given number)
  - ```
    lua `<lua code that evaluates to a boolean>`
    ```
    (mind the backticks! scroll down for further explanation)

  `<actions>` has the form `action1+action2+...` and these are valid actions:

  - `shadowban`
  - `engine`
  - `boost`
  - `ipban`
  - `close`
  - `alt` (automatically includes `close`, just like the Alt button)
  - `panic` (enables Chat Panic)
  - `notify` (posts a message in Zulip )

## Lua

Your Lua code can make use of the `user` object that has the following methods: `name`, `email`, `ip`, `ua` and `fp`. Call like this: `user:ip()`. All methods return a string. If no fingerprint is provided, `fp()` returns `<NO PRINT>`

Example command using Lua:

```
signup rules add lua-rule if lua `string.find(user:name(), "a")` then notify
```
The above rule notifies Zulip for every username that contains `a`.

That's just a simple example; you can put any valid Lua code in it. That means you can use it to combine conditions (for example "name contains ... AND IP starts with ..."), more complex pattern matching (http://lua-users.org/wiki/PatternsTutorial), etc.

Need anything that's not available? Ping me on Zulip and I'll look into adding it.