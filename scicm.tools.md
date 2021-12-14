## scicm.tools.crop(cmapin,vmin=0.0,vmax=1.0,name_newcmap=None) [[source]](https://github.com/MBravoS/scicm/blob/master/scicm/tools.py#L1)

Crop colourmap between vmin/vmax values. Can also register the new colourmap with matplotlib.

Call signature:

`scicm.tools.crop(cmapin,**kwargs)`

### Parameters:
&nbsp;&nbsp;&nbsp;&nbsp;_**cmapin: str or object**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A string with the name of the colourmap or the colourmap object.

&nbsp;&nbsp;&nbsp;&nbsp;_**vmin/vmax: float, optional**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If given, the normalised low/high limits to select from the source colourmap. Values must be in the [0,1] range and `vmin<vmax`. Defaults to `vmin=0` and `vmax=1` (i.e., returns the input colourmap).

&nbsp;&nbsp;&nbsp;&nbsp;_**name_newcmap: str, optional**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If given, defines the name to register with matplotlib.

### Returns:

&nbsp;&nbsp;&nbsp;&nbsp;_**matplotlib.colors.LinearSegmentedColormap**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Colour map object with the new colour map.

<br><br>
## scicm.tools.stitch(cmapin,vmin=0.0,vmax=1.0,name_newcmap=None) [[source]](https://github.com/MBravoS/scicm/blob/master/scicm/tools.py#L1)

Crop colourmap between vmin/vmax values. Can also register the new colourmap with matplotlib.

Call signature:

`scicm.tools.crop(cmapin,**kwargs)`

### Parameters:
&nbsp;&nbsp;&nbsp;&nbsp;_**cmapin: str or object**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A string with the name of the colourmap or the colourmap object.

&nbsp;&nbsp;&nbsp;&nbsp;_**vmin/vmax: float, optional**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If given, the normalised low/high limits to select from the source colourmap. Values must be in the [0,1] range and `vmin<vmax`. Defaults to `vmin=0` and `vmax=1` (i.e., returns the input colourmap).

&nbsp;&nbsp;&nbsp;&nbsp;_**name_newcmap: str, optional**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If given, defines the name to register with matplotlib.

### Returns:

&nbsp;&nbsp;&nbsp;&nbsp;_**matplotlib.colors.LinearSegmentedColormap**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Colour map object with the new colour map.


<br><br>
## scicm.tools.merge

Crop colourmap between vmin/vmax values. Can also register the new colourmap with matplotlib.

Call signature:

`scicm.tools.crop(cmapin,**kwargs)`

### Parameters:
&nbsp;&nbsp;&nbsp;&nbsp;_**cmapin: str or object**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A string with the name of the colourmap or the colourmap object.

&nbsp;&nbsp;&nbsp;&nbsp;_**vmin/vmax: float, optional**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If given, the normalised low/high limits to select from the source colourmap. Values must be in the [0,1] range and `vmin<vmax`. Defaults to `vmin=0` and `vmax=1` (i.e., returns the input colourmap).

&nbsp;&nbsp;&nbsp;&nbsp;_**name_newcmap: str, optional**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If given, defines the name to register with matplotlib.

### Returns:

&nbsp;&nbsp;&nbsp;&nbsp;_**matplotlib.colors.LinearSegmentedColormap**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Colour map object with the new colour map.