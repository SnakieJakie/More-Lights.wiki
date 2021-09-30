If you're having trouble loading More Lights with your source port, then this page is for you.

It should be noted that the base More Lights PK3 loads GLDEFS lumps based what IWad is selected, via [Lump Filtering](https://zdoom.org/wiki/Lump_filtering). You shouldn't have a problem with a game loading a GLDEFS lump from another. (EX: Having Strife's GLDEFS lump loading in HeXen.) 

**It is recommended to load More Lights before mods, as its dynamic lighting may overwrite other GLDEFS lumps. More Lights is not expected to overwrite Glowing Flats effects.**

# Drag-and-drop

"The simplest method. Select the mod files to load, and then drag and drop them over ZDoom's executable. If the mod files are not in the same directory as ZDoom, you will need to open a file manager window in each directory. You can also drag the mod file over a shortcut to the ZDoom executable." -[ZDoom Wiki](https://zdoom.org/wiki/Installation_and_execution_of_ZDoom)
![](https://i.imgur.com/ROoHuKk.png)

# Using a Doom Mod Loader such as ZDoom Loader.

"This might be the best method. Select a frontend and install it. Instead of starting ZDoom directly, start the frontend. This will let you select which mod to load and set additional command line parameters as well. Refer to the frontend's documentation." -[ZDoom Wiki](https://zdoom.org/wiki/Installation_and_execution_of_ZDoom)

![](https://i.imgur.com/MCb1rWm.png[)

# AutoLoad

This is my favorite way of loading More Lights. 

Open your GZDoom .ini file. (gzdoom.mybadassusername.ini)

Then, in the [Global.Autoload] section, type Path= and then put the path of the More Lights PK3 file. 
![](https://i.imgur.com/EYRLqqa.png)

The same methods can be used for the separate WADs.
