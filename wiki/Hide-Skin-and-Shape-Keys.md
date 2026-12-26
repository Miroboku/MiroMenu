# Hide skin and set shape keys

A part of an outfit can do two more things **while it is visible**:

- hide other material slots, for example the skin under it;
- set shape keys, for example raise the feet for heels.

When the player takes the part off, all of it is undone.

**You need:** MiroMenu 0.18.0 or newer, and the skin split into several slots ([[Prepare your outfit|Prepare-Your-Outfit]]).

## How to write it

In the row of a **Part**, double-click the cell **Parameter / part: hides**. Separate several things with `;`.

| You write | While the part is visible |
|---|---|
| `3; 5` | Slots 3 and 5 are hidden |
| `TipToes=1` | The shape key `TipToes` is at 1 |
| `3; TipToes=1` | Both |

A number alone is a slot. A name with `=` and a number is a shape key.

## Example: jacket and bodysuit

The slots of the mesh:

| Slot | Content |
|---|---|
| 0 | Jacket |
| 1 | Bodysuit |
| 2 | Skin that is always visible |
| 3 | Skin under the jacket only |
| 4 | Skin under the bodysuit only |
| 5 | Skin under both |

The rows in the form:

| Use | Type | Slot | Parameter / part: hides | Label in the menu | Default |
|---|---|---|---|---|---|
| ☑ | Part | 0 | `3; 5` | Jacket | 1 |
| ☑ | Part | 1 | `4; 5` | Bodysuit | 1 |

What the player sees:

- Both on: skin 3, 4 and 5 is hidden.
- Jacket off: skin 3 appears. Skin 5 stays hidden, because the bodysuit still covers it.
- Both off: all skin is visible.

Do not tick the skin slots themselves. Players do not need switches for them.

## Something that always applies

Outfits with heels usually need the feet raised all the time. Add a row without a switch:

1. Press **Add a row...** and enter `Part`.
2. Double-click its **Slot** cell and clear it.
3. In **Parameter / part: hides**, write `TipToes=1`.

The row works always and makes no switch in the menu.

## Order

Rows work from top to bottom. If two visible parts set the same shape key, the later one wins.

## Rules

- **Do not tick "Use" on a shape key that a part sets.** The slider would override it.
- Write shape key names exactly as in the mesh.
- If the tool says a cell `is not clear`, check for a missing `=` or a wrong separator.

## A known problem

If a player presses **Reset** while a part is hidden, its switch jumps to "on" but the part stays hidden. Switching it off and on again fixes it.
