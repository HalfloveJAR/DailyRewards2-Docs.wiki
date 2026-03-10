## Using Custom Model Data IDs
In v2.1.11 and newer, you can now use custom model data IDs for the items displayed within the /rewards menu. This can be useful for server owners using plugins like Oraxen, ItemsAdder, or any other resource pack/plugin with custom models or textures.

_Note: Custom model data can be a bit tricky, so please make sure you're configuring the correct material ID and custom model ID as defined in your resource pack. If you need some help, feel free to reach out me via DMs or on my Discord._

## How to Configure Custom Model Data IDs
After downloading the resource pack you'd like to use, make sure you determine the custom model ID of the texture/model you'd like to configure.
1. Navigate to the DailyRewards2 plugin folder and open the `config.yml` file.
2. Find whatever item you'd like to change the model data of.
3. Add the line `custom_model_id: <value` (For example, custom_model_id: 10001)
4. Save the `config.yml` file when you're done making changes
5. In the console, or in-game with proper permissions, use the `/ar reload` command.
After you have completed this, the next time you open the /rewards menu, the item you modified will have the custom model data ID applied to it. When you load a resource pack that has the item with the data ID you defined, it should now be displayed in the /rewards menu the way you configured it.

Example usage:
```
  claimed:
    material: MINECART
    custom_model_id: 10001
    prefix: '&7'
    add_lore:
    - '&f'
    - '&8Claimed.'
```