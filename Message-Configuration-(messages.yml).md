You can customize all messages and message sounds from the messages.yml file.
To disable the sound effect for a specific message, you can set the volume to `0.0`.
```no-permission:
  message: '&cYou do not have permission to do that!'
  sound: BLOCK_ANVIL_LAND
  volume: 1.0
  pitch: 2.0
locked:
  message: '&cYou have not reached this claim streak yet!'
  sound: BLOCK_CHAIN_PLACE
  volume: 1.0
  pitch: 2.0
claim-unavailable:
  message: '&eYou can''t claim this for another %time_remaining%'
  sound: ENTITY_VILLAGER_NO
  volume: 1.0
  pitch: 1.0
already-claimed:
  message: '&cYou already claimed this day.'
  sound: ENTITY_TURTLE_EGG_CRACK
  volume: 1.0
  pitch: 2.0
placeholder:
  reward-unavailable: '&eNext in &f%time_remaining%'
  reward-available: '&a&lReward Available!'
```