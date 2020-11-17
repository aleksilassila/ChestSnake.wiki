# ChestSnake wiki

## How To Play?

Move around using GUI buttons, or use hotkeys (1, 2, 3, 4 by default) on any of the GUI buttons. Hotkeys are mapped to following directions: 1 - left, 2 - up, 3 - right, 4 - down. Grow your snake and score by eating food. You will earn extra score based on how quickly you can get to the next food.

## config.yml with comments
``` yaml
speed: 1.5                              # Ticks per second
biggerDisplay: false                    # Make the display 6x9 instead of 3x9
foodScore: 20                           # How much score eating food gives
timeBonus: 2                            # How much score one time bonus gives. When snake moves, it loses one time bonus.
timeBonusesPerFood: 7                   # Time bonuses per food. Eating food will reset amount of time bonuses.
snakeBlock: PURPLE_STAINED_GLASS_PANE   # What block will be used to display snake. (Spigot Material ENUM)
backgroundBlock: none                   # What block will be used to fill the game background. (Spigot Material ENUM)
```

## Commands

- `/snake`, `/snake play`
    + Play ChestSnake
- `/snake highscores`, `scoreboard`, `top`
    + Show ChestSnake scoreboard
- `/snake help`
    + Show commands, version and How To Play


## Permissions

| Permission                   | Description                | Default |  
| ---------------------------- | -------------------------- | -----   |  
| `chestsnake.play`            | Play ChestSnake            | `true`  |  
| `chestsnake.highscores.view` | View ChestSnake scoreboard | `true`  |  

## Custom locales

You can translate this plugin or edit the messages by creating custom `messages.properties` file in the plugin folder. You can find an example properties file [here](https://github.com/aleksilassila/ChestSnake/blob/main/src/messages.properties). All special unicode characters should be escaped, like all § (\u00a7) symbols in the default messages.properties locale file.

If you have translated the plugin into another language, consider supporting the plugin by submitting the translation to me, so that I can add it as a language option for everyone.
