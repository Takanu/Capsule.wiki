It's pretty easy to do once you know the basic setup and that's what i'll be describing here.


# Export Presets and File Locations
Before we can decide what to export we should make a single Export Preset and File Location item.

## Making an Export Preset
Export Presets are made and organized in the Addon Preferences menu (open up the Preferences Menu > Add-ons > Search for "Capsule").

You can either...
* Browse the Saved Presets menu and add one you like to your file by selecting it on the list and hitting the big "Add to Active Export Presets" button

![](https://i.imgur.com/q4pSfnA.png)

* Open the Active Export Presets menu and click the + button next to the list box.  You can double-click the list text to rename the preset, then change the General and File Format settings below the list box to your liking.  Be sure to hover the cursor over options to see more details about what it does.

![](https://i.imgur.com/fH9ScLW.png)

## Making a File Location
File Locations are made and organized in the Properties Panel (go to the Scene tab, then open the Capsule dropdown menu).  In this menu you'll see three more dropdown menus - Export List, File Locations and Export Options.

![](https://i.imgur.com/KdpEHjN.png)

* Open the File Locations dropdown and click the + button next to the list box, and double-click the new item to rename it to your liking.

* Under the list box is a text entry box with a file button attached to it.  Smack that file button to browse for the location you wish the File Location to be attached to.  

REALLY IMPORTANT COOL THING: In the file browser if you click the cog icon in the top-right corner you'll see a tickbox called 'Relative Path'.  Leaving it on means that your exports will always be exported relative to the location of the .blend file's location.  Tick it off if you always want to save it in one specific location regardless of where the .blend file is moved, saved or shared.

![](https://i.imgur.com/OI69Xze.png)


# Marking and Editing Objects and Collections
Now we have an Export Preset and File Location we can assign them to our exports!

![](https://i.imgur.com/ShqPzlO.png)

* In the 3D View open the Sidebar and click on the Capsule tab.  This menu will let you edit the export settings of anything you select.

* The top of the menu has a "Objects" and "Collections" tab.  Use this to switch modes between editing Object exports and Collection exports.

* Below that you'll see a box with a triangle and text label that shows the currently selected object(s) and collection(s).  

* If you have more than one of either selected in the 3D view _**you can click the triangle to reveal all the objects and collections you have selected**_ with tickboxes next to them.  You can use those ticks to decide what you actually want to assign export properties to (VERY IMPORTANT for collections as objects will often belong to multiple).

Below this are the settings available to assign to potential exports:

![](https://i.imgur.com/0YW8psN.png)

* Enable Export - Enables the item to be exported with Capsule.
* Origin Export - Decides how the origin of the item is decided.  If Scene is selected, the origin of the export will be the origin of the scene and if Object, it will be the origin of the Object being edited (or the object defined if you're editing a collection).
* Hierarchy (Collections only) - Determines how many levels down in the Collection's hierarchy Capsule will fetch objects for export.
* File Location - The location you want to export the selected item to (hey you made this beforehand!)
* Export Preset - The export preset you want to use to export the selected item (hey you also made this beforehand!)

Thats it.  As long as you have an Object or Collection marked for export and as long as it has a File Location and Export Preset defined it can be exported.

# Finally Exporting It
To export it, simply hit the Export All button either in the Selection menu or in Capsule's Properties Panel menu under Export Options.  You can also choose "Export Selected" if you have a lot of items marked for export and you only want to export a few.

The nice thing about Capsule is once you have the Export Presets or File Locations you want it becomes very easy to export things - simply tick it and select the things you want.  As you edit your file and make changes you can hit "Export All" or "Export Selected" and Capsule will update your exports without you having to do anything else.