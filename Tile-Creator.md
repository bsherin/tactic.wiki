This is an alternative interface to the Module Viewer, which provides a more scaffolded environment
for creating tiles. Read this warning befor using it.

**Warning: The Tile Creator is new and can muck up existing tiles.
 When editing an existing tile you should first make a copy of the tile.**

Here's the issue: The Tile Creator works by parsing the raw code for a tile class. This won't always work perfectly, 
and not all elements of existing tile classes are captured. Then, when a tile is saved from the Tile Creator,
it merges the various elements into the raw code for the tile class. That also doesn't work perfectly
in all cases.

A little bit about how to use it:

The large box on the left-hand side is where you write the code that will be the `render_content` method
in your new tile. In short, what you need to understand is that this bit of code must return the html
that will be displayed in your tile. Thus, the last line in the box should be a `return` statement.

The area on the right-hand side of the interface allows you to create and edit various resources 
and metadata for your tile.

![](imgs/creator-right.png)

The **options** tab is where you specify [Tile Options](Tile-Structure#options) that will appear on 
back of your tile. These are referred to in your code as `self.option_name`. You can also specify
the name of variables that will be **exports** for your tile. (Exported variables are available as pipes
to other tiles. Note that these must be instance variables assigned values in your code
in this manner `self.option_name =  ...`. )

The **methods** tab displays additional methods defined within a tile class. 
This is for advanced users. But if you use the tile creator to look at existing 
tiles they will often have methods that are visible hear.

As in the module viewer, you can get a quick view of the API by clicking the "Show API" button. 
This will give you a little browsable view at the right.
