## Reward Menu Configuration
It is typically an annoying task to configure a plugin's GUI using a raw configuration file, so I created an entirely in-game configuration for the reward menu. After configuring your reward menu in-game, confirming your changes will instantly apply the changes to the /reward menu for all users. 

### Restoring the Reward Menu to Default Settings
All values the /reward menu uses to generate the in-game GUI is stored in the `DailyRewards2/menu-data.yml` file. I highly recommend you do not modify this file manually as it is very easy to break. That being said, if you do break the `menu-data.yml` file or you simply wish to reset the menu to its default settings, you can delete the `DailyRewards2/menu-data.yml` file entirely, then restart your server. Doing this will restore your in-game reward menu to its default settings.

## How to Use the In-Game Menu Configuration
To use the in-game menu configuration, you must have the `dr.admin` permission.
1. In-game, enter the command `/ar menuconfig`
2. Left-Click to bedrock item to increase the menu size, Right-Click to reduce the menu size. The size you set will be the amount of rows in the reward GUI. This value must be between 1 and 5 rows.
3. Click the lime concrete labeled "Confirm" to confirm your menu size setting.
4. Left-Click a slot to determine where you would like the profile item to appear. You can click the skull item to remove the profile item entirely.
5. Click the lime concrete labeled "Confirm" to confirm your profile item placement.
6. Left-Click a slot to determine where you would like the "Next Page" item to appear.
7. Right-Click a slot to determine where you would like the "Previous Page" item to appear.
8. Click the lime concrete labeled "Confirm" to confirm your page navigation item placement.
9. Left-Click any empty slots to determine where you would like to place day buttons. You must have at least one day button placed in the menu. Click a day button you already placed to remove it.
10. Click the lime concrete labeled "Confirm" to confirm your day buttons placement.
11. If you are happy with your changes, press the lime concrete labeled "Confirm" to save your changes and reload the plugin. Alternatively, click the red concrete labeled "Cancel" to discard your changes and exit the configuration menu.

### Video Walk-through
[![Tutorial Video](https://img.youtube.com/vi/yhZUMHWqCTE/0.jpg)](https://www.youtube.com/watch?v=yhZUMHWqCTE)
