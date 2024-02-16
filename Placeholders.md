## Internal Placeholders
Internal placeholders can be used within the config.yml and messages.yml files of the DailyRewards2 plugin.
* `%time_remaining%` - How much time is left until the player's next reward is available
* `%player%` - The name of the player
* `%streak_time_remaining%` - How much time is left until the player's streak expires
* `%total_days_claimed%` - The total amount of days the player has claimed a reward
* `%best_streak%` - The longest daily login reward claim streak the player has reached
* `%current_streak%` - The current daily login reward claim streak the player has

## PlaceholderAPI Placeholders
PlaceholderAPI placeholders can be used in any plugin that supports PlaceholderAPI. You must have [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/) installed for this.
* `%DailyRewards2_time_remaining%` - How much time is left until the player's next reward is available
* `%DailyRewards2_streak_time_remaining%` - How much time is left until the player's streak expires
* `%DailyRewards2_total_days_claimed%` - The total amount of days the player has claimed a reward
* `%DailyRewards2_best_streak%` - The longest daily login reward claim streak the player has reached
* `%DailyRewards2_current_streak%` - The current daily login reward claim streak the player has
* `%DailyRewards2_can_claim_reward%` - If the player can claim their next reward it will display a configurable message. If the reward is not available, it will display a secondary configurable message. Both messages can be edited in your messages.yml file.
