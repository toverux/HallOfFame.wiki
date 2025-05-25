A few users might encounter a crash on startup when using Hall of Fame.

This is not due to the mod itself, but rather the pressure put on the game's UI engine on startup when a lot of mods initialize at the same time and Hall of Fame attempts to patch the menu UI.<br>
Those are confirmed bugs of Coherent Gameface.

If you have this issue, you can mitigate it by disabling the Main menu integration in the mod settings but still load it on-demand by pressing the ‘H’ key while on the main menu, when the game is in a more stable state.

If you’re stuck in the situation where you can’t access the mod options because the game crashes, you can set this option manually in the mod's settings file:

Open the file `%localappdata%low\Colossal Order\Cities Skylines II\ModsSettings\HallOfFame\HallOfFame.coc`.
Create it if it does not exist.

```

```