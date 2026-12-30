# Deal-Optimizer-Mod (fixed for Schedule I 0.4.9)

> [!IMPORTANT]
> This is an **unofficial fixed version** of [Deal Optimizer Mod](https://github.com/xyrilyn/Deal-Optimizer-Mod) by [xyrilyn](https://github.com/xyrilyn) and [zocke1r](https://github.com/zocke1r). All credit for the original mod goes to them.
>
> Version 1.4.0 stopped working after game updates: the counteroffer box was empty and the console filled with errors. This fork fixes the `IL2CPP` and `Mono` versions for Schedule I 0.4.9. See the [changelog](CHANGELOG.md) for the full list of changes.
>
> Please report problems with this version [here](../../issues), not to the original authors.
>
> Original mod: [GitHub](https://github.com/xyrilyn/Deal-Optimizer-Mod) | [Nexus Mods](https://www.nexusmods.com/schedule1/mods/515)

A MelonLoader mod that optimizes deals for the Steam game [Schedule I](https://store.steampowered.com/app/3164500/Schedule_I/)

> [!NOTE]
> All features of this mod are for both versions of the game (`Mono` and `IL2CPP`) unless otherwise stated. (See [Installation](#installation) for more information.)

> [!IMPORTANT]
> | Version | Mod version | Game version |
> | - | - | - |
> | `IL2CPP` | 1.5.4 | Schedule I 0.4.9 |
> | `Mono` | 1.5.4 | Schedule I 0.4.9 (loads in game, not fully tested yet) |

**Features:**
* Evaluates the current offer and displays its probability of success in the Counteroffer UI
* Displays the price per unit of the current offer in the Counteroffer UI
* Displays the maximum daily cash for the customer in the Counteroffer UI
* Attempts to set a price for the current quantity that has the highest probability of success during Counteroffers
* Automatically sets the maximum daily cash the customer has during Offers
* Adds a Product Evaluator window to the Product Manager App in your phone to check whether customers will buy your product (from yourself or their dealers) and for how much
* Supports manual mod configuration via `UserData/MelonPreferences.cfg`
* `[IL2CPP-only]` Supports mod configuration via the [Mod Manager Phone App mod](https://www.nexusmods.com/schedule1/mods/397) with live updates

## Installation
> [!NOTE]
> Schedule I has two versions: `Mono` and `IL2CPP`. You should pick the mod version based on the game version you are playing.
> 
> You can select your game version via Steam > Schedule I > Properties > Betas > Beta Participation. By default, it will be `none` (which is `IL2CPP`, the normal version of the game which most players will play on).
> 
> If you are playing using `none` or `beta`, use the `IL2CPP` version of this mod.
> 
> If you are playing using `alternate` or `alternate-beta`, use the `Mono` version of this mod.

1. Install the [.NET 6 Runtime](https://dotnet.microsoft.com/download/dotnet/6.0) (x64). MelonLoader needs it for the `IL2CPP` version of the game.
2. Install [MelonLoader](https://github.com/LavaGang/MelonLoader) for the game. The `IL2CPP` version of this mod was tested with MelonLoader 0.7.5.
3. After installing MelonLoader for the game, run the game once for MelonLoader to setup. Exit the game.
4. Remove older Deal Optimizer files and HighBaller from the `Mods` folder.
5. Download the [latest release](../../releases/latest) for your version of the game and place it in `SteamLibrary\steamapps\common\Schedule I\Mods`.
6. Run the game through Steam. The mod is enabled automatically and requires no further setup.
7. To update the mod, follow steps 4 and 5 again. To remove the mod, delete it from your `Mods` folder. Its settings are stored in `UserData\MelonPreferences.cfg`.

## Configuration
> [!TIP]
> The Melon Preferences file is located at `Schedule I\UserData\MelonPreferences.cfg`

* For Mono:
    * Exit the game. Manually edit `MelonPreferences.cfg` in any text editor. Save the file and then run the game.
* For IL2CPP:
    * Method 1: Exit the game. Manually edit `MelonPreferences.cfg` in any text editor. Save the file and then run the game.
    * Method 2: Install [Mod Manager Phone App mod](https://www.nexusmods.com/schedule1/mods/397) and use it to configure this mod.

| Options | Description | Default |
| - | - | - |
| CounterofferUIEnabled | Enable the Counteroffer UI | true |
| PricePerUnitDisplay | Display the price per unit in the Counteroffer UI | true |
| MaximumDailySpendDisplay | Display the customer's maximum daily spend in the Counteroffer UI | true |
| CounterofferOptimizationEnabled | Enable optimization for Counteroffers | true |
| MinimumSuccessProbability | Minimum success % for optimization | 98 |
| StreetDealOptimizationEnabled | Set Street Deal prices to the best average payout (price x chance of success) | true |
| StreetDealNeverBelowFairPrice | Never set Street Deal prices below the fair price. If the customer can't afford it, the fair price stays. | false |
| ProductEvaluatorEnabled | Enable Product Evaluator feature | true |
| PrintCalculationsToConsole | Print calculation steps to the MelonLoader console | false |

## Building

1. The mod exists in two versions. Select the project folder based on the version of the game you are intending to run:
    - Default: `IL2CPP` (.NET 6.0)
    - Alternate: `Mono` (.NET Standard 2.1)
2. Run the game once with MelonLoader installed, so the assemblies the project references exist.
3. Run the matching command in the project folder:
    - `IL2CPP`, in `src/IL2CPP`:
      ```
      dotnet build DealOptimizer_IL2CPP.csproj -c Release -p:GameDir="C:\path\to\Schedule I"
      ```
    - `Mono`, in `src/Mono` (the game has to be on the `alternate` branch):
      ```
      dotnet build DealOptimizer_Mono.csproj -c Release -p:GameDir="C:\path\to\Schedule I"
      ```
4. Copy the `.dll` from `bin\Release` to the `Mods` folder.

## License & Credits

Original mod: [Deal Optimizer Mod](https://github.com/xyrilyn/Deal-Optimizer-Mod) by xyrilyn and zocke1r. This fork was modified in December 2026 with AI assistance (Claude) and is not affiliated with the original authors.

Licensed under the GNU General Public License v3.0, like the original. See [LICENSE](LICENSE).

[MelonLoader](https://github.com/LavaGang/MelonLoader) is licensed under the Apache License, Version 2.0. See [LICENSE](https://github.com/LavaGang/MelonLoader/blob/master/LICENSE.md) for the full License.

This mod is not sponsored by, affiliated with or endorsed by Unity Technologies or its affiliates.
"Unity" is a trademark or a registered trademark of Unity Technologies or its affiliates in the U.S. and elsewhere.
