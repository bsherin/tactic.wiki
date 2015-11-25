This is the second part of the Tile API. These are the commands that we want to make available to programmers of new tiles. There's still a lot to figure out here.

Note that all of these need to be accessed from within a tile using self.function(). The reason is that each tile has information about which table it is attached to. Keep in mind that a user might have multiple windows open and that there may be many users using the server at once.

Contents
* [Refreshing a Tile](#refreshing-a-tile)
* [basic data access](Tile-Commands#basic-data-access-and-setting)
* [Filtering and Iteration](#filtering-and-iteration)
* [Plots](Tile-Commands#plots)
* [Other](Tile-Commands#other)

## Refreshing a Tile

```python
    self.start_spinner()
    self.stop_spinner()
```
These start and stop the spinning animation on the tile.

***

```python
    self.refresh_tile_now(new_html=None)
```

Updates the front of the tile using the passed html. If new_html is None then render_content is called to generate the html to be displayed.

-------------------

```python
    self.spin_and_refresh()
```

Starts the spinner, refreshes the tile, then stops the spinner.

-------------------

## Basic data access and setting

------------------

```python
    self.get_document_names()
```

Returns a list of all document names in the current collection.

------------------

```python
    self.get_current_document_name()
```
Returns the name of the current document.

------------------

```python
   self.get_document_data(document_name)
```
Returns all of the data in the document represented as a dictionary. The keys of the dictionary are the values of the \_\_id\_\_ field for each row, represented as integers.

------------------

```python
   self.get_document_data_as_list(document_name)
```
Returns all of the data in the document represented as a list, where each item corresponds to a row.

------------------
```python
   self.get_column_names(document_name)
```
Returns a list containing the column names of the specified document.

------------------

```python
    self.get_number_rows(document_name)
```
Returns the number of rows in the specified document.

------------------

```python
    self.get_row(document_name, row_id)
```
Returns the specified row as a dict. The keys are the column headers.

------------------
```python
    self.get_cell(document_name, row_id, column_name)
```    
Returns the text in the specified cell. **row_id** should be the same as the value in \_\_id\_\_. Right now we are also assuming that is the same as the row number in the table.

------------------
```python
    self.get_column_data(column_name, document_name)
```    
Get all contents of a column as a list. If document_name is not provided or is None then the content of the column from all documents is returned as one long list.

------------------
```python
    self.get_column_data_dict(column_name)
```
Returns a dictionary. The keys of the dictionary are the document names. Each value is a list corresponding to the values in column_name for the document.

------------------
```python
    self.set_cell(document_name, row_id, column_name, text, cellchange=True)
```    
Sets the text in the specified cell. By default generates a CellChange event.

**row_id** should be the same as the value in \_\_id\_\_. Right now we are also assuming that is the same as the row number in the table.

------------------
```python
    self.set_cell_background(document_name, row_id, column_name, color)
```    
Sets the the background color of the specified cell to the given color. The color is used in an expression of the form: $(el).css("background-color", color). So color has to be something that can appear in that expression. ColorMapper.color_from_val() generates the right sort of thing.

**row_id** should be the same as the value in \_\_id\_\_. Right now we are also assuming that is the same as the row number in the table.


------------------
```python
    self.set_row(document_name, row_id, row_dictionary, cellchange=True)
```    
Sets the cells in the row using corresponding entries in the row\_dictionary. The row\_dictionary should have keys that correspond to column names. If some column names don't appear in the dictionary then nothing is done to those columns. By default, generates a CellChange event for each change.

------------------
```python
    self.set_column_data(document_name, column_name, data_list, cellchange=False)
```    
Sets the entire column in a document using the list. Note that, by default, no CellChange events are generated.

------------------
## filtering-and-iteration

```python
    self.get_matching_rows(filter_function, document_name)
```
Returns a list of the matching rows. filter\_function should take a dict (corresponding to a row) as an argument, and should output a boolean. If document_name is missing or None then this will look across all documents in the collection.

------------------
```python
    self.display_matching_rows(filter_function, document_name)
```    
Will cause the table to only display rows matching the filter_function. If document_name is missing or None then this will apply to all documents in the collection.

------------------
```python
    self.clear_table_highlighting()
``` 
Clears a main table highlighting.

------------------
```python
    self.highlight_matching_text(text)
``` 
Highlights matching text in the main table.

------------------
```python
    self.display_all_rows()
```  
Will cause the table to display all rows.

------------------
```python
    self.apply_to_rows(func, document_name)
``` 
Applies the specified func to each row. func should expect a dict corresponding to the row as an input and it should return a dict corresponding to the modified row as output. If document_name is missing or None then this will apply to all documents in the collection.

------------------

## Plots

------------------

Matplotlib figures are subclasses of MplFigure. See the documentation on MplFigure classes. MplFigure has a single method available: convert_figure_to_image().

MplFigure subclasses that are available now are:

```python
    GraphList(value_list, xlabels=None)
```
Makes a simple line plot.

```python
    ArrayHeatmap(data_array, palette_name, **kwargs)
```
Available keyword args are: title, value_range, xticks, xlabels, yticks, labels.

```python
    self.create_figure_html(MplFigureInstance)
```
Given a MplFigure instance this generates html that can be included in a tile to display the figure.

-------------------

## Other

------------------

```python
    self.get_selected_text()
```    
Returns the text currently highlighted by the user

------------------
```python
    self.dm(message_string)
    self.display_message(message_string)
```
Displays a status message somewhere on the screen. The idea is that this will be useful for debuggin tiles.

------------------
```python
    self.get_user_list(list_name)
    self.get_tokenizer(tokenizer_name)
    self.get_pipe_value(pipe_name)
    self.get_weight_function(weight_function_name)
```
When a tile includes a list, tokenizer, pipe, or weight_function as one of the options that appears on the back of a tile, then update_options places the name of the relevant resource in the attribute made available to the tile. These commands make return the object associated with the name.

------------------

```python
    self.build_html_table_from_data_list(data_list, title=None, row_clickable=False):
```
Returns html for a table given data in the form of a list of lists. The first row is treated as the heading row. A title can optionally be given. If row_clickable is True then if the user clicks a row in the table then a TileRowClick event will be generated for the tile and handle_tile_row_click will be called by default. Otherwise, when a user clicks in a cell a TileCellClick event is generated and handle_tile_cell_click will be called by default.

-------------------
```python
    ColorMapper(bottom_val, top_val, color_palette_name)
    ColorMapper.color_from_val(val)
```
ColorMapper is a class for creating mappings between values and colors. ColorMapper() creates the class instance. bottom_val and top_val specify the value range. color_palette_name is the name of the matplotlib color_palette. These can be selected by the user using the palette_select option type.

-------------------

## Other parts of the namespace

Currently nltk, numpy, and matplotlib are in the namespace and available to tiles. I think ultimately we will want a lot more. We are going to need to think what sorts of analysis and visualization libraries we want to make available to tiles. Right now there are a few of my own modules loaded. But this needs to be thought about.

We're also going to want some unique capabilities, such as the ability to highlight text in the table in different colors. This might require some special colormap facilities.

## Still more questions

We're probably going to want to make it easy for the user to tokenize all text in a column, to apply a stop_list. More generally, we'll want some good classes for managing vocabularies. Right now my standard Vocabulary class is there. We might want to use that. Alternatively we might decide that nltk's frequency distribution tools are all that is needed.

Another big question: Do we want a tile to be able to create an entirely new document? Seems like there's no reason not to allow this. This would be one way that a tile could re-chunkify the data.

We might also want to facility re-chunkifying in other ways.

Special functions for managing timecodes.

Right now the system treats every cell as if it just contains text. It's up to the tile programmer to treat cells differently. Do we want to make it possible to attach types to columns?