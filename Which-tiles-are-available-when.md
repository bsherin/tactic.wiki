I'm not sure if this page has the right title, but here's the deal. If you open up a project window, before explicitly loading any tiles from your library, the tile menus will be populated from small collection of tiles. These tiles are drawn from the tile _repository_. More specifically, it includes all of the tiles from the repository that have the tag "default."

Next, suppose you go to your tile library and click **load** to load a tile. Immediately, the tile menus in every open project window should be updated to include the new tile. The new tile is available universally, across all of your open projects.

This has an impact on what happens if you **save a project.** Right now, when you save a project, the project makes a note of all of the tiles that are open in the user environment. Then, if the project is loaded some time later, it will make sure that all of these tiles are available in the user environment. If they are not, it will load them. Note that it finds the tiles by name, it does not use a saved version of the tile code.

Suppose you **edit a previously loaded tile** in the module viewer, then click "save and load." In that case, any new versions of this tile will have the new version of the code. Existing tiles will not be modified. 

<p align="center">
<img src="https://github.com/bsherin/tactic/blob/master/documentation_resources/images/blank_user_manage.png" width="500">
</p>