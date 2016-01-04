There are two parts to the tile API.

(1) The structure/basic architecture of tiles and how they are integrated into the system.
(2) The commands available to programmers that can be used within the structure of the tile.

In this page, I'll just discuss (1). Then, in the next page, [Tile Commands](Tile Commands), I'll discuss (2).

Every user tile is a subclass of `TileBase`, which is itself a subclass of `threading.Thread`. Each tile has a queue to which events are added by the system. It periodically checks this queue to for events to handle.

The simplest user tile subclasses `TileBase` and includes a method named `render_content`. This method will be called by the system whenever the tile receives a RefreshTile event from the system.

``` python
    @user_tile
    class MyTile(Tilebase):
        def render_content(self):
            # user code here
            return new_html
```

The method render_template should return html that will be displayed in the body of the tile. The decorator `@user_tile` informs the system that the following class is a tile that should be displayed in the menu of user tiles available for the user.

A more elaborate tile might look like this:

```python
    @user_tile
    class MyTile(TileBase):

        @property
        def options(self):
            return  [
            {"name": "number_to_show", "type": "text"," placeholder": self.to_show},
            {"name": "text_source", "type": "column_select", "placeholder": self.text_source},
            {"name": "my_list", "type": "custom_list", "placeholder": self.my_list, "special_list": mylist}
        ]

        def render_content(self):
            # user code here
            return new_html
```

## Options
The new ingredient here is options. Each tile can include a property named options that defines what fields will be displayed on the back of the tile. This property should be a list of dicts. Each dict should have three keys: name, type, and placeholder. name informs the name of the field, type is the type, and placeholder is the initial value. At present there are 6 types:

* *text*. A single line text field.
* *int*. An integer.
* *textarea*. A multi-line text field.
* *column_select*. Displays a popup list with the names of the columns in the table.
* *document_select*. Displays a popup list with the names of the documents in the collection.
* *tokenizer_select*. Displays a popup list of available tokenizers.
* *list_select*. Displays a popup list of the users lists.
* *palette_select*. Displays a popup list of available matplotlib color palettes. These can be used in tandem with with ColorMapper.
* *pipe_select*. Displays a popup list of available variables exported by other tiles.
* *custom_list*. Displays a popup list of special list. Requires an extra attribute in option dict named "special_list."
* *weight_function_select*. Displays a popup list of available weight functions.
* *boolean*. Displays a checkbox.

By default, when the user clicks “submit” on the back of the tile, the values in each of the fields will be stored in variables in the tile. For example, if a user has an option field named “participant,” then the value entered there by the user will be stored in self.participant in the tile (when the user clicks submit).   More on this below.


## Events and default handlers
I suspect that a large fraction of user tiles will look like the second example above. But there are more elaborate possibilities. The full list of events handled by tiles follow. When each of these events is received, a method within the tile is called. Each of these is handled, in some manner, by TileBase (although sometimes it does nothing). But they can also be handled by a user tile to introduce custom behavior.

* *RefreshTile*. When a tile receives this event, it calls `render_content()`. This does nothing by default.
* *UpdateOptions*. This event is generated when the user clicks submit on the back of the tile. When a tile receives this event, it calls `update_options(form_data)`, with form_data being a dictionary containing the data in the fields. The version of update_options in TileBase takes these values and assigns them to attributes of the tile. In the case of list_select, tokenizer_select, pip_select, and weight_function_select, the name of the relevant resource attribute will contain the name of the resource as a string. One of the functions must be used to access the string associated with the resource. In the case of the int option, update_options converts this to an int. The default version of update_options also shows the front the tile, then does a spin_and_refresh.
* *TileButtonClick*. This event is generated when the user clicks a button within the body of a tile (i.e., one that was placed there by a call to render_content). When this event is generated, TileBase calls `handle_button_click(value, doc_name, active_row_index)`, where value is the button value. By default, this does nothing.
* *CellChange*. This event is generated when the user changes the content of a cell in the table. When it receives this event, it calls `handle_cell_change(column_header, row_index, old_content, new_content, doc_name)`. column\_header is the name of the column; row\_index is the row number; old\_content is the text that was previously in the cell; new\_content is the new text in the cell.
* *TextSelect*. This event is generated when the user highlights text in a cell. TileBase calls `handle_text_select(selected_text, doc_name, active_row_index)`. By default this does nothing.
* *PipeUpdate*. This event is generated when a pipe property (a tile’s exported property value) is updated. It calls `handle_pipe_update(pipe_name)`. (I think this might not be implemented yet.)
* *TileWordClick*. This event is generated when the user clicks on a word anywhere on the front of a tile. (I think the text has to be on an element of class .word-clickable.) This calls `handle_tile_word_click(clicked_word, doc_name, active_row_index)`. By default this searches the visible table for any appearances of click\_word and highlights them.
* *TileRowClick*. Generated when user clicks a table cell on a tile that is of class .row-clickable. This calls `handle_tile_row_click(clicked_row, doc_name, active_row_index)`. clicked_row has a list of text of the cells in the row.
* *TileCellClick*. Generated when user clicks a table cell on a tile that is of class .cell-clickable. This calls `handle_tile_cell_click(clicked_text, doc_name, active_row_index)`. clicked_text is the text content of the cell.
* *TileSizeChange*. This event is generated when the user changes the size of the tile. By default, when this this event is generated, self.width and self.height are changed to the new values. Then `handle_size_change()` is called.

In addition, there are some events that I think it is unlikely that the user will want to mess with
    
* *ShowFront*. By default this shows the tile’s front by calling `this.show_front()`.
* *StartSpinner, StopSpinner*. By default, these start and stop the tile spinners (the animations showing that the tile is busy working on something). To do this, TileBase calls `self.start_spinner()` and `self.stop_spinner()`
* *RefreshTileFromSave*. By default, this tells the tile to use the html in `self.current_html` for the front side of the tile.
* *RebuildTileForms*. This tells the tile to rebuild the html for the back side of the tile.

## Working directly with events
Truly advanced users might want to mess with a tile’s handle_event method. Every time that the tile receives an event it calls `handle_event(event_name, data)`, where event_name is the name of the event, and data is a dictionary containing any associated data. A user tile can have its own handle_event method. If so, in most cases the thing to do will be to pass events on to TileBase, like so:

```python
    def handle_event(self, event_name, data=None):
        if event_name == "TextSelect":
            self.selected_text = data["selected_text"]
        TileBase.handle_event(self, event_name, data)
```
You can also, if you choose, post events directly to a tiles events queue:

```python
  self.post_event(event_name, data=None)
```