# Level and Running Game

DataTable Pro shows the actors of the open level as a table. While the game runs in the editor, it can also show the actors of the running game, change them, and keep the good values for the level.

## Open Actors

1. Click **Level** above the list on the left. The list shows the classes of the actors in the open level.
2. Click a class, for example your lights. **All Actors** opens everything.

To open exactly the actors you selected in the viewport or the Outliner, click **Open n Selected Actors** under the list. You can also right-click an actor and choose **Edit in DataTable Pro**, or **Edit All '…' Actors in DataTable Pro** for all actors of its class.

The table shows the actors that are loaded and whose level is visible. Actors inside a Level Instance are listed while the Level Instance is open for editing. In a World Partition level, load the region with the actors first.

## Columns

Every actor has columns for its Outliner folder, its location, rotation, and scale, its own properties, and a few values of its components. **Class** and **Level** appear when the actors have different ones. **Columns > Choose Columns...** adds every other property, for example the intensity of a light component.

## Edit Actors

Edit the cells as in every other table. The level changes at once, and **Ctrl+Z** undoes it.

| To do this | Do that |
|---|---|
| Find an actor in the level | Double-click its row, or click **Focus**. The camera moves to it |
| Keep the selection of table and level together | Turn on **Sync Selection** |
| Add an actor | Click **Add Actor**. It is placed in front of the camera |
| Duplicate actors | Select rows and press **Ctrl+D** |
| Rename an actor | Click its name, press **F2**, and type a new one. This is the name in the Outliner; two actors can have the same |
| Rename several actors | Select rows and press **F2** |
| Delete actors | Select rows and click **Delete**. Unreal asks when a level Blueprint or another actor uses one of them |
| Add, rename, or remove a component | Select rows, right-click, and open **Components**. See [Change Components of Many Blueprints](21_Blueprints_And_Components.md#change-components-of-many-blueprints) |
| Choose another actor in a cell | Click the arrow in the cell and pick the actor. The button beside the arrow, shown while the pointer is on the row, selects this actor in the level and moves the camera to it |
| Save | Press **Ctrl+S**. This saves the level, or the files of the actors when the level keeps one file per actor |

All of this can be undone with **Ctrl+Z**.

Some values are locked. The message says why:

| Reason | What to do |
|---|---|
| The actor belongs to a Level Instance | Edit the Level Instance |
| The level is locked | Unlock it in the Levels window |
| The movement of the actor is locked | Turn off **Transform > Lock Actor Movement** |
| The component is created by the construction script | Change the script or its variables. The script would overwrite the value |

## Running Game

Use this to tune values while you play, and to keep the ones that feel right.

1. Open the actors as a table.
2. Start the game in the editor.
3. Click **Running Game** in the toolbar. The table now shows the same actors in the running game, and its values follow the game.
4. Change a value. It works in the game at once.
5. The button **n Game Changes** counts what you changed.
6. Choose **n Game Changes > Keep in Level...**, during the game or after you stopped it.
7. Check the preview and click **Keep (n)**. The values are written to the actors of the level, as one Undo step.
8. Save the level.

To forget the changes, choose **n Game Changes > Discard**.

To see everything that lives in the game, also the actors it created, such as the player, switch from **Level** to **Running Game** under the list on the left and choose a class.

### Good to Know

- **Changes end with the game unless you keep them.** They are not lost when you stop: they wait under **n Game Changes** until you keep or discard them, or close the editor. The button is shown while the table contains these actors.
- A change in the running game cannot be undone with **Ctrl+Z**. After **Keep in Level...** the level has a normal Undo step.
- Only the last value of a cell is remembered. All parts of a color count as one change.
- Changes you make in a **Details** panel are counted too, while a table of the running game is open.
- Actors that the game created can be changed, but there is no actor in the level that could keep the value.
- In a World Partition level, a value can only be kept while the region with the actor is loaded in the editor. The preview says which actors are missing.
- The same is true for variables that are not **Instance Editable**. The table shows them in the running game, but an actor in the level has no value of its own for them.
- While the game runs, only values can be changed. Stop it to add, duplicate, rename, or delete actors.
- The marks of the **Quality** page are not shown in the running game.

Previous: [Blueprints and Components](21_Blueprints_And_Components.md) · [Documentation Index](INDEX.md) · Next: [String Tables and Translations](23_String_Tables_And_Translations.md)
