### I have this Lua error when I do X or Y

Post it under the [Issues](https://github.com/mtthsw/LynUI/issues) section. Also include the following:

- The Lua error you get
- Steps to reproduce the error
- If possible, a screenshot

### Do you have or planning a healing layout?

I did, yes. But I have thrown away the idea. Use Grid or VuhDo for that. It's quite easy to get a fitting look with these addons.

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

### Do you have a BigWigs or Deadly Boss Mods Skin?

No, not really. But you can use one of the Lyn statusbar textures which are available to get the look of a "small bar below" the text, like my player unit frame.

### How can I add hotkey bindings?

1. Open `rButtonTemplate_Lyn/theme.lua`
2. Search for `hotkey`
3. Change the `alpha` value from 0 to the value you like (1 is fully visible)

### How can I use your button skin on my WeakAura icons?

Not possible. Best you could do is when you use [CleanIcons](http://www.wowinterface.com/downloads/info19844-CleanIcons-Thin.html)

### How can I add more action bars?

1. Open `rActionBar_Lyn/layout.lua`
2. Remove the `--` in front of the following lines: `147` and `165`
3. If you are already ingame, reload your UI by typing `/rl` into the chat.
4. `ESC > Interface Options > Action Bars` activate the remaining action bars.

### How can I move the Info bar?

1. Open `LynInfoBar/modules/bar.lua`
2. Remove the `--` in line 15
3. Add `--` in line 16
4. Remove the `--`on line 29
5. Add `--` in line 30

That, however, **only** changes the Info bar. 

### How can I move the tooltip?

1. Open `LynTooltip/modules/tip.lua`
2. Edit the `TipPosition` values.

### You changed the position of your bottom bar again, my action bars and buffs are not like yours!

1. Type in `/rab reset` into the chat.
2. Type in `/rbf reset` into the chat.

### I modified my action bar positions in the .lua file, why don't I see anything?

Type in `/rab reset` into the chat.

### I modified my buff positions in the .lua file, why don't I see anything?

Type in `/rbf reset` into the chat.

### Is it possible to show reputation on the experience bar?

No, I removed that. I am planning on adding that as an external bar, so you can show it even if you are not at maximum level. This is, however, at low priority for me.

### How can I move a specific unit frame?

1. Open `oUF_Lyn/lyn.lua`
2. Search for `oUF:Factory(function(self)`, after that
3. Change the `SetPoint()` values of the specific frame you want to move

### How can I disable raid or party frames?

1. Open `oUF_Lyn/lyn.lua`
2. Search for `self:SetActiveStyle'Lyn - Party'` or `self:SetActiveStyle'Lyn - Raid'`
3. Delete or comment out everything from this party till the `party:SetPoint` or `raid:SetPoint` part. Including that line.

### How can I change <insert anything here> on the unit frames?

As I always stated, this is my personal UI, I have no time and, especially, desire to give support for modifying my UI. Because when I do, you also want help if something does not work while doing so.

All I can say about that is: you can find **everything** about the unit frames in `lyn.lua` inside the `oUF_Lyn` folder. I know the code is messy, still working on it, but you get the clue if you give it a try.

### Do you have a link for donations?

[Yes](https://www.paypal.me/winkelmann).