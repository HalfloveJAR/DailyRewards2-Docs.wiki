The main configuration file is the config.yml file.
```
# Set to true to enable debug logging in the console. This is useful for troubleshooting.
debug-log: false

# Should the plugin refresh rewards for players using a cooldown or at a specific time of the day?
# Valid options are "cooldown" or "time"
claim-mode: "cooldown"

### Used only when claim-mode = "time"
# What time of the day should rewards refresh for everyone?
fixed-time-reset:
  hour: 0        # 0-23
  minute: 0      # 0-59
  timezone: "UTC"


### Used only when claim-mode = "cooldown"
# The length of one day cycle in milliseconds; For example, setting this to 86400000 (24 hours)
# means that there will be a new reward available every 24 hours and players will have
# 24 hours after a reward becomes available to claim it before they lose their streak
day-length: 86400000

# Players with the 'dr.grace' permission will receive extra time (in milliseconds) added to their last chance to claim a reward.
# For instance, if your day-length is 24 hours, players typically have 24 hours to claim their next reward before their streak resets.
# If 'streak-grace-time' is set to 12 hours and the player has the permission, they will have a total of 36 hours to claim their next reward.
streak-grace-time: 43200000

# Setting this to true will automatically open the reward menu when you join the server. Only if you can claim your next reward.
open-menu-on-join: true

# Setting this to true will send a reminder message to a player when logging in if they have new rewards available
# The reminder message and sound can be configured in the messages.yml file under "new-reward-available".
reward-reminder-on-join: false

# Player's will need the following permission in order for the open-menu-on-join feature to work for them. Setting this to '' means
# a permission is not required for open-menu-on-join to work.
open-on-join-permission: ''

# How often (in seconds) should the plugin check if connected players have any available rewards (Set to 0 to disable).
# If there is a reward available for each player when this is checked, they will be sent a notification message
# That can be configured in the messages.yml file under "new-reward-available".
check-for-rewards-cycle: 300

# If multiple players share the same IP address, they will share cooldowns.
# For example, if player 1 and 2 both have the same IP, if player 1 claims a reward, both players 1 and 2 will have that cooldown.
# WARNING 1: If multiple people play different accounts in the same house, this will affect them.
# WARNING 2: It is possible to bypass this feature by using some VPNs or Proxies.
block-alternate-accounts: false

# If mysql is set to false, the plugin will store data locally as an H2 file. When MySQL is enabled, the plugin will use the configured
# MySQL information below. Using invalid credentials will cause the plugin to disable itself.
mysql:
  enabled: false
  address: 'localhost'
  database: 'dailyrewards2'
  username: 'admin'
  password: 'password'
  table-name: 'player_data'
  # (in milliseconds) How long a connection lives. Set this lower than your
  # database's wait_timeout to prevent "Connection has already been closed" errors.
  max-lifetime: 270000
  # (in milliseconds) How often to "ping" an idle connection to check if it's
  # still alive. This prevents firewalls/networks from dropping the connection.
  keepalive-time: 60000

reward-settings:
  # How many ticks should we wait between each command being sent
  delay: 4
  sound: 'UI_HUD_BUBBLE_POP'
  volume: 1.0
  pitch: 2.0

# What display name colors and item materials should the different states of the GUI items have
menu:
  title: "Daily Rewards"
  sound: 'BLOCK_ENDER_CHEST_OPEN'
  volume: 1.0
  pitch: 2.0

  # CUSTOM MODEL DATA (Optional)
  # You can now add 'custom_model_id: <number>' to any item below to use custom textures
  # from your resource pack (Works with Oraxen, ItemsAdder, or vanilla packs).
  # If you don't want to use a custom model, simply remove the line or set it to -1.

  filler:
    name: '&r'
    material: 'BLACK_STAINED_GLASS_PANE'
    # custom_model_id: 10005
    # enchanted: true
    sound: 'BLOCK_NOTE_BLOCK_SNARE'
    volume: 1.0
    pitch: 2.0
  navigation-next:
    name: '&eNext Page'
    material: 'SPECTRAL_ARROW'
    # custom_model_id: 10006
    # enchanted: true
    sound: 'ENTITY_BAT_TAKEOFF'
    volume: 1.0
    pitch: 2.0
  navigation-back:
    name: '&ePrevious Page'
    material: 'ARROW'
    # custom_model_id: 10007
    # enchanted: true
    sound: 'ENTITY_BAT_TAKEOFF'
    volume: 1.0
    pitch: 0.0
  profile:
    name: '&6&l%player% Info'
    material: 'skull:%player%'
    # custom_model_id: 10008
    # enchanted: true
    sound: 'BLOCK_NOTE_BLOCK_BIT'
    volume: 1.0
    pitch: 2.0
    lore:
      - '&f'
      - '&eTotal Days Claimed: &f%total_days_claimed%'
      - '&eBest Streak: &f%best_streak%'
      - '&eCurrent Streak: &f%current_streak%'
      - '&f'
      - '&7&lNext reward in %time_remaining%'
      - '&7Streak expires in %streak_time_remaining%'
      - '&7'
  locked:
    material: 'FURNACE_MINECART'
    # custom_model_id: 10001
    # enchanted: true
    prefix: '&8'
    add_lore:
      - '&f'
      - '&8Locked.'
  claimed:
    material: 'MINECART'
    # custom_model_id: 10002
    # enchanted: true
    prefix: '&7'
    add_lore:
      - '&f'
      - '&8Claimed.'
  available:
    material: 'TNT_MINECART'
    # custom_model_id: 10003
    enchanted: true
    prefix: '&a'
    add_lore:
      - '&f'
      - '&2Available'
      - '&a&lClick to Claim!'
    sound: 'BLOCK_AMETHYST_BLOCK_PLACE'
    volume: 1.5
    pitch: 1.0
  next:
    material: 'CHEST_MINECART'
    # custom_model_id: 10004
    # enchanted: true
    prefix: '&e'
    add_lore:
      - '&f'
      - '&eUp next in...'
      - '&7%time_remaining%'

# "Days", "Windows", or "Cycles"; Configure each day's display information and reward commands
# Please visit the wiki for help and more information on how to set this up
days:
  1:
    name: '&lDay 1'
    lore:
      - '&7Basic Random Rewards'
      - '&f- x8 Iron Ingots'
      - '&fOR'
      - '&f- x1 Diamond'
      - ''
      - '&6Premium Rewards'
      - '&f- x1 Emerald'
    rewards:
      default:
        random: true
        permission: ''
        message: ''
        commands:
          - 'minecraft:give %player% iron_ingot 8'
          - 'minecraft:give %player% diamond 1'
      premium:
        permission: 'dr.premium'
        message: '&eYou also earned a premium reward for being VIP'
        commands:
          - 'give %player% emerald 1'
  2:
    name: '&lDay 2'
    lore:
      - '&7Basic Random Rewards'
      - '&f- x8 Iron Ingots'
      - '&f- x1 Diamond'
    rewards:
      default:
        random: false
        permission: ''
        message: ''
        commands:
          - 'minecraft:give %player% iron_ingot 8'
          - 'minecraft:give %player% diamond 1'
  3:
    name: '&lDay 3'
    lore:
      - '&7Basic Rewards'
      - '&f- $500'
    rewards:
      default:
        permission: ''
        message: ''
        commands:
          - 'eco give %player% 500'
  4:
    name: '&lDay 4'
    lore:
      - '&7Basic Rewards'
      - '&f- $500'
    rewards:
      default:
        permission: ''
        message: ''
        commands:
          - 'eco give %player% 500'
  5:
    name: '&lDay 5'
    lore:
      - '&7Basic Rewards'
      - '&f- $500'
    rewards:
      default:
        permission: ''
        message: ''
        commands:
          - 'eco give %player% 500'
  6:
    name: '&lDay 6'
    lore:
      - '&7Basic Rewards'
      - '&f- $500'
    rewards:
      default:
        permission: ''
        message: ''
        commands:
          - 'eco give %player% 500'
  7:
    name: '&lDay 7'
    lore:
      - '&7Basic Rewards'
      - '&f- $500'
    rewards:
      default:
        permission: ''
        message: ''
        commands:
          - 'eco give %player% 500'
  8:
    name: '&lDay 8'
    lore:
      - '&7Basic Rewards'
      - '&f- $500'
    rewards:
      default:
        permission: ''
        message: ''
        commands:
          - 'eco give %player% 500'
```