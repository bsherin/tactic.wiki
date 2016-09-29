The helpfully-titled "Main" interface is where you do the real work with Tactic. It's what you see when you load a data collection or a project. There is a menu bar at the top. The column menu can be used to hide columns, add new columns, or reorder columns. Note that hiding columns doesn't delete them, and selecting "unhide" from the column menu will make all hidden columns reappear. Hidden columns are also available to tiles.

Use the Project menu to save the current state of a project. You can also export the data table in a few different ways: (1) you can export it as a data collection back to your library, (2) you can export the visible document as a CSV file on your local machine, and (3) you can export all of the documents to an excel file.

![](imgs/20160929-094941.png)

There are some useful buttons at the top of the panel that holds the table. In the top-left corner is a button that shrinks the entire table down to a single small icon. This gives you more space to work with tiles. There's also a popup for selecting which document will be visible, and some search buttons.

You can resize columns by clicking on the lines that separate them. You can also change the area available for the table to display by clicking at the right edge of the table. This doesn't resize the table, it just hides part of it.

## Working with tiles

The other menus at the top of the main interface allow you to created analysis tiles. From the "word" menu, you can select the WordFreqDist option to create a tile.

![](imgs/20160929-095746.png)

If you then click on the **show/hide options** button, you'll see the options for this tile. Fill these in and click submit to run the tile.

There are also buttons at the top of a tile. Some of these need some explanation. The **show container log** button displays, within the tile, the log of the docker container within which the tile runs. This will show everything that is written to stderr or stdout. If you use a ```print``` statment the output will appear there. (It's unfortunate that the word "log" means something different in this case.) 

The **send to log** button writes a version of the tiles contents to the log, which is visible at the bottom of the  main interface. This will be just a copy of the tile's html unless the programmer of the tile has implemented an overriding method to write something different. (This is explained in the part of the documentation on creating tiles.)

The **log parameters** button displays, in the log at the bottom of the screen, a table containing the values of the various options, as specified on the back of the tile.

The **recreate from library**, refreshes the tile, but it does so by grabbing the current version of the code from the library. Then it reruns the tile, keeping the options the same. This is intended for the situation in which you are making changes to a tile's code, and then wanting to rerun it to see the effects.

You can reposition tiles by clicking and dragging in the colored area at the top. You can also resize tiles by clicking and dragging in the lower right-hand corner.

## The Log

At the bottom of the main interface is the log. The top of the log looks like this.

![console_top_img](images/console_top_img.png)

As mentioned above, if you click the log button on a tile, then the tile will send some sort of information to the log. That's useful for tracking what you're doing over time. The top of the Log has a button the can be used to add an editable text field to the bottom of the console. Note that the content of the Log is saved when a project is saved. In addition, there's a mysterious button that opens the log in a separate browser tab. The purpose of this separate viewer is to make it easier to capture the Log for use in other applications. For example, using Evernote's capture plugins for browsers produces nice results. It is possible to make some changes to the log in this separate tab. However, changes made there are *not* saved when you save the project.