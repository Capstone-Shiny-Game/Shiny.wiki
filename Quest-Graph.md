# Quest Graph Extensibility
**a/k/a how to make new kinds of things available in editor**

Unity's graph editor functionality is not fun to write code for. Fortunately,
the quest graph system is designed to be highly extensible through a handful of
flexible and simple scriptable objects.

## Adding a new kind of utility node

All quest graph nodes are backed by scriptable objects that inherit from
`QSNodeSO`. To create a new kind of utility (non-quest) node, start by creating
a new `.cs` script file under Assets > QuestSystem > QuestTypes. The file should
define a class that extends `QSNodeSO` and overrides `InitializeEditor`. For
really simple helper nodes, feel free to add the class to `QSUtilityNodeSOs.cs`
Be sure to call the same method on the base class and define values for `Name`,
`Inputs`, `Outputs` (the ports), and `Options` (checkboxes and text boxes on
the node itself.)

```cs
public class ExampleXorNodeSO : QSNodeSO
{
    public override void InitializeEditor()
    {
        base.InitializeEditor();
        Name = $"Xor #{ID.Substring(ID.Length - 4)}";
        Inputs = new List<QSData>() {
            new QSData("A", typeof(QSUnlock)),
            new QSData("B", typeof(QSUnlock)),
        };
        Outputs = new List<QSData>() {
            new QSData("A xor B", typeof(QSUnlock)),
        };
        Options = Empty;
    }
}
```

By convention, we include the last four digits of the node's ID in its default
name so that all freshly created nodes will have distinct, conflict-free names.
`Empty` is an empty list defined in the base class for convenience.

Suitable types for input and output ports are:

- `QSUnlock` (which is intended to represent dependencies between quests, a
quest unlocks for the player to work on after the previous quest is completed--
or some combination of previous quests if nodes such as And and Or are used)
- `QSLink` (which is intended to associated currently active quests with
supporting utility nodes that perform actions such as spawning items or setting
dialog)
- `ItemSO` (for an item)
- `QSNPC` (for an NPC)

Suitable types for on node options are:
- `bool` (shown as a checkbox)
- `string` (shown as a textbox)

If needed, we can add numeric types if it would be helpful.

Finally, you will need to inform the quest system of the existence of your
exciting new scriptable object! Add a new item to the `NodeTypes` list of
`QSTypes.cs`.

```diff
    public static partial class QS
    {
        public static readonly List<(string, Type)> NodeTypes = new List<(string, Type)>()  {
            ("Quest/Super Amazing Quest Type", typeof(DeleteThisQSExampleQuestNodeSO)),
            ("Action/Awesome Quest Helper Action", typeof (DeleteThisQSExampleActionNodeSO)),
            ("Utility/Start", typeof (QSStartNodeSO)),
            ("Utility/And", typeof (QSAndNodeSO)),
            ("Utility/Or", typeof (QSOrNodeSO)),
++          ("Utility/Xor", typeof (ExampleXorNodeSO)),
        };
    }
```

The string you use on the left hand side of the tuple is important because it is
used by the editor to sort the node type into a friendly-named menu entry. Put a
menu name before a slash and a short type name after. You can put things into
further submenus with more slashes. The menus we currently use are:

- Quest (for quest nodes)
- Action (for action nodes such as spawning items or triggering dialog during
quests)
- Utility (for simple utility nodes such as And or Or)
- NPC (for NPCs; do ***not*** add to this folder, see below for adding
new NPCs)
- Item (for items; do ***not*** add to this folder, see below for adding new
items)

If you have the quest graph editor open, close and reopen it for the new node
type to become available.

![image](https://user-images.githubusercontent.com/28764843/156258126-61c9cd8a-50a4-4d19-966f-c959243bf857.png)

## Adding a new kind of quest

Adding a new type of quest node is very much the same as adding a new utility
node above. Quest nodes, though, should have an Unlock input and Completed
output port. We generally also include a "Visible to player" option as we might
want certain "quests" to be used to only track internal state such as invisible
dependencies before a quest rather than an actual quest that should be presented
to the player.

```cs
public class BeAwesomeQuestNodeSO : QSNodeSO
{
    public override void InitializeEditor()
    {
        base.InitializeEditor();
        Name = $"Be Awesome Quest #{ID.Substring(ID.Length - 4)}";
        Inputs = new List<QSData>() {
            new QSData("Unlock", typeof (QSUnlock)),
            new QSData("This NPC", typeof (QSNPC)),
            new QSData("wants that item", typeof (ItemSO)),
        };
        Outputs = new List<QSData>() {
            new QSData("Completed", typeof (QSUnlock)),
            new QSData("Active", typeof (QSLink)),
        };
        Options = new List<QSData> {
            new QSData("Visible to player", typeof (bool)),
        };
    }
}
```

```diff
    public static class QS
    {
        public static readonly List<(string, Type)> NodeTypes = new List<(string, Type)>()  {
            ("Quest/Super Amazing Quest Type", typeof(DeleteThisQSExampleQuestNodeSO)),
++          ("Quest/Be Awesome Quest", typeof(BeAwesomeQuestNodeSO)),
            ("Action/Awesome Quest Helper Action", typeof (DeleteThisQSExampleActionNodeSO)),
            ("Utility/Start", typeof (QSStartNodeSO)),
            ("Utility/And", typeof (QSAndNodeSO)),
            ("Utility/Or", typeof (QSOrNodeSO)),
            ("Utility/Xor", typeof (ExampleXorNodeSO)),
        };
    }
```
![image](https://user-images.githubusercontent.com/28764843/156258221-47fd910c-afe2-4735-a524-51ecfd855dc5.png)

## Adding a new kind of item

The quest system now reads from the item system database! Use the
CreateItemWindow (Editor Tools > Item Editor) to add the new kind of item,

![image](https://user-images.githubusercontent.com/28764843/156257923-82436422-6f94-4425-9ecb-73793e3c5a67.png)

and it will automagically be available in the graph editor! If you have the
quest graph editor open, close and reopen it for the new node type to become
available.

![image](https://user-images.githubusercontent.com/28764843/156257964-a4467e4d-9d13-4aca-8045-ab1410ac459b.png)

## Adding a new kind of NPC

Add the a new entry for the NPC to the `QSNPC` enumeration defined in
`QSTypes.cs`.

```diff
    public enum QSNPC
    {
        Witch,
++      Farmer,
    }
```

And that's it! The quest system reads from that enumeration and will expose a
new kind of node for the NPC to be used as an input to quest and utility nodes.
If you have the quest graph editor open, close and reopen it for the new node
type to become available.

![image](https://user-images.githubusercontent.com/28764843/156257999-65832299-34c3-4252-ad9d-6f47152310c2.png)
