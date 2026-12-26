# Survival FPS (Unreal C++)

> A first-person survival shooter in Unreal Engine 5.6 and C++, set in a "City of Brass" environment.

The project extends Unreal's first-person template with its own character actions, enemies, weapons and level. It is in development.

## Features

- First-person movement, looking and jumping with Enhanced Input
- Primary action and reload on the player character
- City of Brass environment and enemy assets
- Epic's Shooter variant: weapons, pickups, projectiles and StateTree-driven enemies
- Epic's Horror variant, included for reference

## Files

- `Source/SurvivalFPS/SurvivalFPSCharacter.cpp` - player character
- `Source/SurvivalFPS/SurvivalFPSPlayerController.cpp` - input setup and mobile controls
- `Source/SurvivalFPS/Variant_Shooter/` - template shooter code: weapons, AI and UI
- `Source/SurvivalFPS/Variant_Horror/` - template horror code
- `Content/Maps/FPS.umap` - project level
- `Content/SurvivalFPS/` - project assets
- `Survival Unreal Engine Shooter.docx` - project document

## Getting started

```bash
git clone --depth 1 https://github.com/DURKESH-KUMAR/SurvivalFPS-Unreal-CPP.git
cd SurvivalFPS-Unreal-CPP
```

The repository is large (about 1.5 GB), so `--depth 1` skips the older history.

1. Install Unreal Engine **5.6** and Visual Studio 2022 with the **Game development with C++** workload.
2. Right-click `SurvivalFPS.uproject` and choose **Generate Visual Studio project files**.
3. Open `SurvivalFPS.uproject`, let Unreal build the `SurvivalFPS` module when asked, then press **Play**.

## Author

**Durkesh Kumar S** - [GitHub](https://github.com/DURKESH-KUMAR) | [LinkedIn](https://www.linkedin.com/in/durkeshkumar)
