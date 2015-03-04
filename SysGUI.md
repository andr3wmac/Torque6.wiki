SysGUI is an easy to use GUI system built into Torque 6. Though it could be, it's not intended to be used in a final product. It's meant for use for editors, temporary GUI for testing, etc. Hence the name SysGUI (short for System GUI). 

Elements
--------

 - **beginScrollArea/endScrollArea** : All elements created between begin/end will be contained in a scrollable area.
 - **label** : Text label.
 - **list** : List of selectable items.
 - **checkBox** : A checkbox.
 - **slider** : Numeric value slider, requires a minimum and maximum value.
 - **textInput** : Text input box.
 - **button** : Pressable button with label.
 - **separator** : Visual separator for dividing up sections of elements.

Usage
-----

SysGUI can be used from TorqueScript, main engine code, and from Plugins via PluginLink.SysGUI. Elements are created sequentially from to bottom so if you call checkBox followed by slider the checkBox display above the slider. Each element returns an ID number so it can be deleted or changed. SysGUI also has seek and clearSeek commands in case you need to add an element before/after an existing element.

Example
-------

    Link.SysGUI.beginScrollArea("My first SysGUI Dialog!", 5, 5, 200, 150);
    Link.SysGUI.separator();
    Link.SysGUI.label("Hello World!");
    Link.SysGUI.button("My Button", "", NULL);
    Link.SysGUI.separator();
    Link.SysGUI.endScrollArea();

The above code used in a plugin will create a scrollable GUI area at (5, 5) spanning to (200, 150) that contains, from the top down, a separator, label, button and finally another separator before the bottom.