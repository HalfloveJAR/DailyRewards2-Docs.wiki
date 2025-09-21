You can customize all messages and message sounds from the messages.yml file.
To disable the sound effect for a specific message, you can set the volume to `0.0`.
```
# This message and sound are sent to the player when they do not have the required permission to perform an action.
no-permission:
  message: '&cYou do not have permission to do that!'
  sound: BLOCK_ANVIL_LAND
  volume: 1.0
  pitch: 2.0
# If a player clicks a locked day reward this message and sound will play.
locked:
  message: '&cYou have not reached this claim streak yet!'
  sound: BLOCK_CHAIN_PLACE
  volume: 1.0
  pitch: 2.0
# If a player clicks their next day reward, but it isn't available, this message and sound will play.
claim-unavailable:
  message: '&eYou can''t claim this for another %time_remaining%'
  sound: ENTITY_VILLAGER_NO
  volume: 1.0
  pitch: 1.0
# If a player clicks an already claimed day, this message and sound will play.
already-claimed:
  message: '&cYou already claimed this day.'
  sound: ENTITY_TURTLE_EGG_CRACK
  volume: 1.0
  pitch: 2.0
# These messages will are used by the `%DailyRewards2_can_claim_reward%` placeholder or the %time_remaining% placeholder for example.
# The message displays depends on if the player has a reward available or not. 
placeholder:
  time_remaining:
    hour: Hour
    hours: Hours
    minute: Minute
    minutes: Minutes
    second: Second
    seconds: Seconds
    never: Never
  reward-unavailable: '&eNext in &f%time_remaining%'
  reward-available: '&a&lReward Available!'
```