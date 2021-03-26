### NOTE
* Extremely large values will result in parse error for some number variables
* Invalid values will be ignored and replaced with the default (i.e. invalid KeyCodes, negative numbers, numbers not in range of Accepted)
* Dependent variables are checked atomically; any value not in range will result in default values used for all dependent variables  
* Default seed used by game is the current time

### Digger

| Key         | Default | Accepted       | Description |
|-------------|---------|----------------|-------------|
| "MaxGameTime" | 100.0 | ℝ > 0          | Maximum seconds elapsed before game ends. Note: can be used to measure number of presses within a certain time, or to automatically progress battery after inactivity |
| "DigAmount" | 100     | ℕ > 0          | Amount of keystrokes to hit the bottom. Will round up to multiples of 10 as there are 10 blocks to dig. A `DigAmount` of 100 means each block will take 10 keystrokes to break |
| "DigKey"    | “B”     | [Accepted Unity KeyCodes](https://github.com/BryanChiu/Mactivision/blob/master/Mactivision%20Mini-Games/Assets/Scripts/Metrics/KeyCodeDict.cs) | Key used to dig

### Feeder

| Key                      | Default | Accepted                  | Description |
|--------------------------|---------|---------------------------|-------------|
| "Seed"                   | null    | string                    | Seed used for for random-number-generation |
| "MaxGameTime"            | 90.0    | ℝ > 0                     | Maximum seconds elapsed before game ends. Note: each food dispensed takes on average 4.5 seconds, but varies depending on AverageUpdateFrequency and speed/correctness of the player |
| "MaxFoodDispensed"       | 20      | ℕ > 0                     | Maximum food items dispensed before game ends |
| "UniqueFoods"            | 6       | 2 ≤ ℕ ≤ 7                 | Amount of unique food items used. Will choose randomly from the list `[hamburger, pizza, taco, hotdog, donut, ice cream, muffin]` |
| "AverageUpdateFrequency" | 3.0     | ℝ > 0                     | Average amount of food items dispensed in between food choice updates. Will always be at least 1, or an update after every dispense |
| "UpdateFreqVariance"     | 0.3     | 0 ≤ ℝ ≤ 1                 | Variance of `AverageUpdateFrequency`. If `AverageUpdateFrequency = 3`, a variance of 0 means it will always be 3 dispenses in between food choice updates. A variance of 1 will allow `+/- 4` (-1 to 7), so it will be 1 to 7 dispenses between food choice updates |

### Rockstar

| Key                  | Default | Accepted                  | Description                                                                             |
|----------------------|---------|---------------------------|-----------------------------------------------------------------------------------------|
| "Seed"               | null    | string                    | Seed used for for random-number-generation                                              |
| “MaxGameTime”        | 30.0    | ℝ > 0                     | Maximum seconds elapsed before game end                                                 |
| "RockstarChangeFreq" | 1.0     | ℝ > 0                     | Average frequency in seconds at which the destination of the rockstar changes           |
| "RockstarVelocity"   | 2.5     | 0 < ℝ ≤ `SpotlightVelocity` | Constant velocity of the rockstar. Dependent on `RockstarVelocity`                    |
| "SpotlightVelocity"  | 3.0     | 0 < `RockstarVelocity` ≤ ℝ | Constant velocity of the spotlight. Dependent on `SpotlightVelocity`                   |
| "MeterChangeFreq"    | 2.0     | ℝ > 0                     | Average frequency in seconds at which the meter changes velocity                        |
| "MeterMinVel"        | 5.0     | 0 < ℝ ≤ `MeterMaxVel` < `MeterUpVel` | Minimum amount per second the meter drops. Meter level is in range `0-100`. Dependent on `MeterMaxVel` and `MeterUpVel` |
| "MeterMaxVel"        | 30.0    | 0 < `MeterMinVel` ≤ ℝ < `MeterUpVel` | Maximum amount per second the meter drops. Meter level is in range `0-100`. Dependent on `MeterMinVel` and `MeterUpVel`     |
| "MeterUpVel"         | 60.0    | 0 < `MeterMinVel` ≤ `MeterMaxVel` < ℝ | Constant amount per second the meter is raised by the player. Meter level is in range `0-100`. Dependent on `MeterMinVel` and `MeterMaxVel` |
| "MeterGoodRange"     | 60.0    | 0 < ℝ < 100               | The range on the meter considered a good level, centered at 50; meter level is in range `0-100`. A value of 60 means that when the meter level is `20 < level < 80`, it is in the good range |
| "LeftKey"            | “A”     | [Accepted Unity KeyCodes](https://github.com/BryanChiu/Mactivision/blob/master/Mactivision%20Mini-Games/Assets/Scripts/Metrics/KeyCodeDict.cs) ≠ `RightKey` ≠ `UpKey` | Key used to move the spotlight left. Dependent on `RightKey` and `UpKey`         |
| "RightKey"           | “D”     | [Accepted Unity KeyCodes](https://github.com/BryanChiu/Mactivision/blob/master/Mactivision%20Mini-Games/Assets/Scripts/Metrics/KeyCodeDict.cs) ≠ `LeftKey` ≠ `UpKey` | Key used to move the spotlight right. Dependent on `LeftKey` and `UpKey`          |
| "UpKey"              | “L”     | [Accepted Unity KeyCodes](https://github.com/BryanChiu/Mactivision/blob/master/Mactivision%20Mini-Games/Assets/Scripts/Metrics/KeyCodeDict.cs) ≠ `LeftKey` ≠ `RightKey` | Key used to move the meter up. Dependent on `LeftKey` and `RightKey`           |
| "EnableAnimations"   | true    | 𝔹                         | Toggle background animation on/off. Animations include side spotlights, coloured lights, crowd, main screen, speakers |
| "MusicTrack"         | 1       | -1 ≤ ℤ ≤ 5                | Select out of five music tracks to be played during the game. -1 means no music, 0 is defaulted to 1 |