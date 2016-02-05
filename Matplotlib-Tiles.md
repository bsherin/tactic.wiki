Tactic includes support for building tiles that display matplotlib images. Every Matplotlib tile must have the minimum elements shown here:

``` python
    @user_tile
    class MyTile(TileBase, MplFigure):

    def draw_plot(self):
        MplFigure.__init__(self)
        # user code here

    def render_content(self):
        self.draw_plot()
        return self.create_figure_html()
```

Notice that, unlike other tiles, matplotlib tiles must subclass both `TileBase` and `MplFigure`. `MplFigure` is a subclass of matplotlib's `Figure` class. In addition, every Matplotlib tile should have a method `draw_plot` that draws directly into the tile instance as it would a matplotlib figure. `render_content` can do other work, but it must call 'draw_plot', and then 'create_figure_html' to generate the html for the tile. Note that 'draw_plot' will also be called each time the user resizes the tile. 