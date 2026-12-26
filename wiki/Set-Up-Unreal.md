# Set up Unreal

You do this once for each Unreal project.

**You need:** Unreal Engine **4.26**, your project, and `MiroMenu_Outfit_Tool.zip` from the MiroMenu download page ([[Install MiroMenu|Install-MiroMenu]]).

## 1. Copy the tool into the project

Unpack the zip and copy its `Content\Python` folder into the `Content` folder of your project. You should end up with:

```
<YourProject>\Content\Python\miromenu_outfit_tool.py
<YourProject>\Content\Python\init_unreal.py
```

**If you already have an `init_unreal.py`**, keep yours and add these two lines to it:

```python
import miromenu_outfit_tool
miromenu_outfit_tool.add_menu()
```

## 2. Turn on two plugins

Open **Edit > Plugins**, search for each name and tick **Enabled**:

- **Python Editor Script Plugin**
- **Editor Scripting Utilities**

You need both. If Unreal offers to restart now, you can wait until step 4.

<!-- ![The two plugins in the Plugins window](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-plugins.png) -->

## 3. Turn on two packaging settings

Open **Edit > Project Settings > Packaging** and turn on:

- **Use Io Store**
- **Generate Chunks**

<!-- ![Use Io Store and Generate Chunks in Project Settings](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-packaging-settings.png) -->

Without them Unreal does not make the separate `.pak`, `.ucas` and `.utoc` files of your mod.

## 4. Restart Unreal and open the form

Close Unreal and open the project again. Then choose **Window > MiroMenu Outfit Tool**.

![MiroMenu Outfit Tool in the Window menu](https://raw.githubusercontent.com/Miroboku/MiroMenu/main/images/ue-open-tool.png)

The form stays above the Unreal window, so you can select assets while it is open.

## The menu entry is missing?

- Check that both files are directly in `Content\Python`, not in a folder inside it.
- Check that **Python Editor Script Plugin** is on, and that you restarted Unreal.
- Try opening the form by hand. In the Output Log, switch the input box to **Python** and enter:

```python
import miromenu_outfit_tool as m; m.open_tool()
```

If a message says `Turn on the plugin "Editor Scripting Utilities" (Edit > Plugins) and restart Unreal.`, the second plugin is still off.

**Next:** [[Prepare your outfit|Prepare-Your-Outfit]]
