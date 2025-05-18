## Configuration Tips
It isn't too difficult to configure custom days or rewards for your server, but you can get pretty detailed with it. I recommend you read more pages within this wiki to learn more about what you can do with Daily Rewards 2.

**Remember! You can type `/ar reload` ingame or in the console to reload your configuration changes without needing to restart your server!**

## Adding a New Day
1. Open your config.yml file and scroll down to the "days" section.
![](https://images.shockbyte.com/knowledgebase/2024-02-15_17-51-31_lUK7K36INw.png)
2. Copy the last reward group, then paste it on the next line.
![](https://images.shockbyte.com/knowledgebase/2024-02-15_17-52-27_Ip3qrKHDGo.gif)
3. Add one to the number/name of the group, then choose a name. If you want the color of the name to be applied by the status of the reward, then do not use color codes in the name as shown.
![](https://images.shockbyte.com/knowledgebase/2024-02-15_17-53-59_7WaoAW47R4.png)
4. Set up your desired lore. Add as many lines as you want.
![](https://images.shockbyte.com/knowledgebase/2024-02-15_17-55-01_xKhF76UTkr.gif)

## Configuring a Day's Rewards
You can configure as many reward groups as you want into a single day. The purpose of this is to give each group their own permission node. This gives you the ability to provide better rewards for higher ranked players, should you choose to do so.
**Each day needs at least one reward group to work!**
1. Choose a name for the reward group.
![](https://images.shockbyte.com/knowledgebase/2024-02-15_17-59-07_F7h0Ih7nvT.png)
2. Choose a permission for the reward group. Player's will need this to receive the reward. Setting this to '' will make it available to everyone.
![](https://images.shockbyte.com/knowledgebase/2024-02-15_17-59-39_TqlgMpLIJW.png)
3. Choose a message for the reward group. When the player claims this reward, they will see this message. Setting this to '' will not send any message.
![](https://images.shockbyte.com/knowledgebase/2024-02-15_18-00-15_W79ElFCrw1.png)
4. Add as many reward commands as you would like to the reward group. You can use any placeholders from [this page](https://github.com/HalfloveJAR/DailyRewards2-Docs/wiki/Placeholders) in any command.
![](https://images.shockbyte.com/knowledgebase/2024-02-15_18-01-33_KHtArEPIPn.gif)
5. (Optional) Repeat these steps and add more reward groups as seen below.
![](https://images.shockbyte.com/knowledgebase/2024-02-15_18-01-59_1ot28RcPym.gif)

## Making a Reward Group Random
You can make individual reward groups random or non random. If the group is set to random, only one of the reward commands associated with it will be selected and given to the person claiming the reward.
You can make a reward group random by simply adding `random: true` to it, like so:
```
days:
  1:
    name: '&lDay 1'
    lore:
      - '&7Basic Random Rewards'
      - '&f- x8 Iron Ingots'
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
          - 'give %player% minecraft:iron_ingot 8'
          - 'give %player% minecraft:diamond 1'
      premium:
        permission: 'dr.premium'
        message: '&eYou also earned a premium reward for being VIP'
        commands:
          - 'give %player% emerald 1'
```
In this example, for Day 1, the default reward group will only select one random reward from the commands. The premium group, however, doesn't have `random: true`, so all the commands in it's list will be distributed.

### Example Multi-Reward Group Day
```
  1:
    name: '&lDay 1'
    lore:
      - '&7Basic Rewards'
      - '&f- &ex1 Vote Key'
      - '&f- $500'
      - ''
      - '&6Sponsors and VIP+'
      - '&f- &ex1 Vote Key'
    rewards:
      default:
        permission: ''
        message: ''
        commands:
          - 'eco give %player% 500'
          - 'cc give p VoteCrate 1 %player%'
      premium:
        permission: 'dr.premium'
        message: '&aYou earned an extra Vote Key, thanks for the support!'
        commands:
          - 'cc give p VoteCrate 1 %player%'
      platinum:
        permission: 'dr.platinum'
        message: '&aYou earned another extra Vote Key, thanks for the support!'
        commands:
          - 'cc give p VoteCrate 1 %player%'
```