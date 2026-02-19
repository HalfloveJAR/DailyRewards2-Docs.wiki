## Commands
The current commands you can use in Daily Rewards 2 include:
* `/Reward` - Opens the reward menu - Requires the `dr.reward` permission.
* `/AdminReward` - View the admin help menu - Requires the `dr.admin` permission.
  * `/AdminReward setcooldown <length in ms> [player]` - Set your own cooldown or set the cooldown of the specified player.
  * `/AdminReward setstreak <number> [player]` - Set your own streak or the streak of the specified player.
  * `/AdminReward addgrace <number> <time unit> [player]` - Add more time to claim a player's next reward. Their grace will return to normal after they claim their next reward.
  * `/AdminReward reload` - Reload the plugin config.yml, messages.yml, and in-game menu.
  * `/AdminReward reload database` - First, closes the database connection and creates a new connection, then it will run a normal plugin reload.
  * `/AdminReward menuconfig` - Open an in-game menu which allows you to configure the size and layout of the /reward menu.

## Permissions
Here are a list of permissions that are offered by the plugin.
* `dr.reward` - Ability to use the `/reward` command.
* `dr.admin` - Ability to use the `/adminreward` command.
* `dr.grace` - If a player has this permission, the configured "streak-grace-time" will be added to their streak expiry timer.
* Each reward group you add to a day block in the config.yml can have its own permission node. Please keep track of the permission nodes you create in the config so you can give them to players later.
* If you configure permission in the `open-on-join-permission` config option, players will require that permission node in order for the `open-menu-on-join` option to function.