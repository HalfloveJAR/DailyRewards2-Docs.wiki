## Using Custom Player Heads / Skull Textures
Added in the 2.1.1 update, you can now use custom skull textures for any item/button within the rewards menu. To do so, you will either need a Base64 string for the skin, or the direct Minecraft texture URL. The steps below will show you how to retrieve one of these options, and how to configure it within the plugin.

Note: You can use `skull:%player%` to use the head texture of the player opening the menu

## How to Get a Custom Skull Texture
There are many websites that provide you with custom skull textures, or you can upload your own skin to the website to generate the Base64 or texture URL yourself. From my experience, the easiest / most convenient website to do this would on [minecraft-heads.com](https://minecraft-heads.com/).
1. Go to the [minecraft-heads.com](https://minecraft-heads.com/) website
2. Search for or browse for your desired head texture
3. When you find your desired texture, scroll down until you see the "For Developers" section
4. Copy either the Base64 value or the Minecraft Texture URL

## How to Configure Custom Skull Textures in Daily Rewards 2
Once you have a Base64 value or texture URL, you can then use it within the plugin by following the steps below.
1. Navigate to the DailyRewards2 plugin folder and open the `config.yml` file.
2. Find whatever item you'd like to change the material of.
3. Set the "material" value to "`skull:<Paste Base64 string or URL here>`"
4. Save the `config.yml` file when you're done making changes
5. In the console, or in-game with proper permissions, use the `/ar reload` command.
After you have completed this, the next time you open the /rewards menu, you will see your custom skull texture being used.

_Note: If you are using a texture URL (not Base64) and the skin is not applying to the skull, try to use the Base64 value instead. The texture URL might be invalid, but the plugin is unable to test for valid texture URLs._


### Video Walk-through
[![Tutorial Video](https://img.youtube.com/vi/s4CHuNxKzIM/0.jpg)](https://www.youtube.com/watch?v=s4CHuNxKzIM)