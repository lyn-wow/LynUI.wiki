### I have this Lua error when I do X or Y

Post it under the [Issues](https://github.com/mtthsw/LynUI/issues) section. Also include the following:

- The Lua error you get
- Steps to reproduce the error
- If possible, a screenshot

### Everytime I relog/restart/whatever my chat settings are resetted!

Yes. It is intentional. If you don't want my settings follow this steps:

1. Open `LynChat/LynChat.toc`
2. Remove the line with `settings.lua`
3. Save
4. Restart game

### Do you have or planning a healing layout?

I did, yes. But if you want a serious healing layout use [Grid2](https://mods.curse.com/addons/wow/grid2) or [Vuhdo](https://mods.curse.com/addons/wow/vuhdo). I only impelement a basic Grid-style layout.

### How can I change the clock format?

Right click on the clock. The Blizzard options work on my clock, too.

### I have a different font than you have on your screenshots!

Yes. That is because the one I use is not free. So I can't include it to my UI.

### Which font are you using in your screenshots?

- The big font is modified [Gotham Narrow Ultra](http://www.typography.com/fonts/gotham/styles/)
- The small one is [Roboto Condensed](https://fonts.google.com/specimen/Roboto+Condensed)

### How can I change the damage font?

1. Open `Lyn/modules/tweaks.lua`
2. Change the font path of `DAMAGE_TEXT_FONT`

I have plenty of fonts in the `assets/font` folder you can choose from. Or add a new.

### Do you have a BigWigs or Deadly Boss Mods Skin?

No, not really. But my fonts and statusbar textures are all in available per SharedMedia.

### How can I use your button skin on my WeakAura icons?

Not possible. Best you could do is when you use [CleanIcons](http://www.wowinterface.com/downloads/info19844-CleanIcons-Thin.html)

### How can I add more action bars?

1. Open `rActionBar_Lyn/layout.lua`
2. Remove the `--` in front of the following lines: `147` and `165`
3. If you are already ingame, reload your UI by typing `/rl` into the chat.
4. `ESC > Interface Options > Action Bars` activate the remaining action bars.

### How can I move the tooltip?

1. Open `LynTooltip/modules/tip.lua`
2. Edit the `TipPosition` values.

But with this settings you will not be able to add it to your Cursor.

### Positions of action bars and buffs look a bit off 

1. Type in `/rab reset` into the chat.
2. Type in `/rbf reset` into the chat.

### I modified my action bar positions in the .lua file, why don't I see anything?

Type in `/rab reset` into the chat.

### I modified my buff positions in the .lua file, why don't I see anything?

Type in `/rbf reset` into the chat.

### How can I move a specific unit frame?

1. Navigate to `oUF_Lyn/units/`
2. Choose which unit frame you want to move. Open the .lua file.
3. Scroll to the bottom and change the `SetPoint` values.

### How can I disable raid or party frames?

1. Open `oUF_Lyn/oUF_Lyn.toc`
2. Delete the line with `raid.lua` or `party.lua`

### How can I change <insert anything here> on the unit frames?

As I always stated, this is my personal UI, I have no time and, especially, desire to give support for modifying my UI. Because when I do, you also want help if something does not work while doing so.

All I can say about that is: you can find **everything** about the unit frames in `lyn.lua` inside the `oUF_Lyn` folder. I know the code is messy, still working on it, but you get the clue if you give it a try.

### Do you have a link for donations?

[Yes](https://www.paypal.me/winkelmann).