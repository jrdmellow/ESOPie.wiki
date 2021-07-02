⚠ If you have not already done so, [set up a key binding](https://github.com/jrdmellow/ESOPie/wiki/Getting-Started#-do-this-first) for at least one ring!

## 💍 Create some Rings
ESOPie is all about rings of slots. Rings can be either be nested or be directly bound to a key.

Open up the ESOPie settings in the Add-Ons submenu.

Under the general settings you will see a secion to Configure Rings and Slots. Here you can click `New Ring` to add an empty ring. The new ring will be selected automatically and from here you can add some slots.

![General settings](images/settings_ringbindings2.png)

## 🎰 Slots slots slots
Slots are the core of ESOPie. All actions are bound to a slot. To create a new slot, select a ring from the `Entry to Configure` dropdown and open the `Configure Selected Ring` submenu.

![Entry to Configure dropdown](images/settings_configure_entrydropdown.png)

Click `New Slot`.

Select the newly created slot from the `Entry to Configure` dropdown.

Set a name for the new slot.

The `Configure Selected Slot` submenu should now be lit up. Open it up and change the icon if desired.

Select an action for the slot to perform when activated. One of the submenus below should be lit up. Open it and configure to your liking.

![Slot configuration](images/settings_configure_selectedslot.png)

## 🎬 Slot Actions
Several slot actions are supported. Most actions should be self-explanatory, however there is one special action that may be confusing at first; `Open Subring` actions will do nothing when activated, instead they must be clicked with Left Mouse while the bound key or button remains held. The displayed ring will close and the subring will take its place. Releasing the binding will activate a selected action within the subring as normal.

## 🖼 Slot Icons
Each slot can have their own icon. You can browse through some preset icons in the slot configuration menu though be warned, opening the icon browser will cause a long pause while the textures are loaded.

Alternatively, if you know the path of the icon you wish to use, you can input it manually into the `Icon Path` textbox. A full list of the available textures can be found [here](https://wiki.esoui.com/Texture_List) or you can use [Black Book Browser](https://www.esoui.com/downloads/info2532-BlackBookBrowser.html) to search and preview all textures directly from the game files.

Lastly, there is a special case for Automatic icons. Simply clear the textbox or select the Gears icon from the browser (it should be the first in the list). When this icon is used, ESOPie will attempt to resolve the correct icon based on the collectible pointed to by the slot's action data. If the icon cannot be resolved, the default icon will be used instead.