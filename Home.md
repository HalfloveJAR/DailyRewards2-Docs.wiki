Welcome to the Daily Rewards 2 Wiki, feel free to navigate the table of contents to find the resource you're looking for.

### Misc. FaQ
* You can use hex color codes in any configuration string with the usage `&#ff2701`
* Each day object you configure must be in order, named in numerical order. For example: 1, 2, 3, 4, 5 are acceptable, while day1, day2, day3, day4 is not
* If you make message string in messages.yml empty, it will not send any message or sound for that node.
  For example:
  ```
  locked:
    message: ''
    sound: BLOCK_CHAIN_PLACE
    volume: 1.0
    pitch: 2.0
  ```
  Since the message is set to '', neither the sound or message for the locked node will be sent to the player when called.
