Add the following to the `config.lua`
```lua
[2] = { -- Change this number to the next index in your array
        label = "LS Water & Power", -- Label for your convenience
        zones = { -- Polyzone Coords
            vector2(733.28, 130.44),
            vector2(731.22, 131.09),
            vector2(733.88, 135.59),
            vector2(735.7, 134.5),
        },
        minZ = 79.7, -- For the polyzone
        maxZ = 83.1, -- For the polyzone
        ignoredJobs = { -- Set jobs that will be ignored
            "police",
            "ambulance"
        },
        -- Alert Configuration
        alertChance = 25, -- Chance to alert the cops
        alertCooldown = 10, -- Time in seconds for cooldown to prevent double trigger
        playSound = true, -- Play sound yes or no
        soundVolume = 0.8, -- Volume of the sound played
        alertPlayer = true, -- Alert player yes or no with a notification
        alarmSound = 'Tresspass_Alarm', -- sound file in interact-sound
        -- Notification Configuration
        notificationText = 'LS Water & Power called the police...' -- Custom text to show, otherwise default is used
    },
```