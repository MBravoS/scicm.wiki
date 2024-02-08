## scicm.tools.crop(cmapin,vmin=0.0,vmax=1.0,name_newcmap=None) [[source]](https://github.com/MBravoS/scicm/blob/master/scicm/tools.py#L9)

Crop colour map between vmin/vmax values. Can also register the new colour map with _matplotlib_.

Call signature:

`scicm.tools.crop(cmapin,**kwargs)`

### Parameters:
&nbsp;&nbsp;&nbsp;&nbsp;_**cmapin: str or object**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;A string with the name of the colour map or the colour map object.

&nbsp;&nbsp;&nbsp;&nbsp;_**vmin/vmax: float, optional**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If given, the normalised low/high limits to select from the source colour map. Values must be in the [0,1] range and `vmin<vmax`. Defaults to `vmin=0` and `vmax=1` (i.e., returns the input colour map).

&nbsp;&nbsp;&nbsp;&nbsp;_**name_newcmap: str, optional**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If given, defines the name to register with matplotlib.

### Returns:

&nbsp;&nbsp;&nbsp;&nbsp;_**matplotlib.colors.LinearSegmentedColormap**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Colour map object with the new colour map.

<br><br>
## scicm.tools.stitch(cmapinlist,vlims,tpoints,name_newcmap='newcmap') [[source]](https://github.com/MBravoS/scicm/blob/master/scicm/tools.py#L58)

Crop colour map between vmin/vmax values. Can also register the new colour map with matplotlib.

Call signature:

`scicm.tools.stitch(cmapinlist,vlims,tpoints,**kwargs)`

### Parameters:
&nbsp;&nbsp;&nbsp;&nbsp;_**cmapinlist: list**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Each element must be either a string with the name of each colour map or the colour map objects.

&nbsp;&nbsp;&nbsp;&nbsp;_**vlims: numpy.ndarray**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; A (N,2) array that contains the vmin and vmax values used for cropping the colour maps and setting the ranges that each crop will take on the new colou rmap. vlims[:,0] are the low limits (vmin) and vlims[:,1] the high limits (vmax).

&nbsp;&nbsp;&nbsp;&nbsp;_**tpoints: list, tuple or numpy.ndarray**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Contains the transition points where the new colour map will transition from one input colour map to the next.

&nbsp;&nbsp;&nbsp;&nbsp;_**name_newcmap: str, optional**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If given, defines the name to register with matplotlib.

### Returns:

&nbsp;&nbsp;&nbsp;&nbsp;_**matplotlib.colors.LinearSegmentedColormap**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Colour map object with the new colour map.

<br><br>
## scicm.tools.merge(cmapinlist,tpoints,name_newcmap='newcmap') [[source]](https://github.com/MBravoS/scicm/blob/master/scicm/tools.py#L138)

Merge together the selected crops from the given list of colour maps. Can also register the new colour map with matplotlib. This is a light wrapper around scicm.tools.stitch, which uses the transition points as the vmin/vmax values to crop each input colour map.

Call signature:

`scicm.tools.merge(cmapinlist,tpoints,**kwargs)`

### Parameters:
&nbsp;&nbsp;&nbsp;&nbsp;_**cmapinlist: list**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Each element must be either a string with the name of each colour map or the colour map objects.

&nbsp;&nbsp;&nbsp;&nbsp;_**tpoints: list, tuple or numpy.ndarray**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbspContains the transition points where the new colour map will transition from one input colour map to the next.

&nbsp;&nbsp;&nbsp;&nbsp;_**name_newcmap: str, optional**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;If given, defines the name to register with matplotlib.

### Returns:

&nbsp;&nbsp;&nbsp;&nbsp;_**matplotlib.colors.LinearSegmentedColormap**_

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Colour map object with the new colour map.
