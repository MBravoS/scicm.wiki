## Installation
As mentioned in the README, installing SciCM is straightforward using _pip_, either from PyPI or directly from GitHub:

```
>pip install scicm
>pip install git+https://github.com/MBravoS/splotch.git@master
```

We are planning to add scicm also to conda-forge in the near future.

## Using the colour maps
Upon importing, all colour maps are registered with _matplotlib_, so they are easily accesible by passing the corresponding name to any function that takes the `cmap` kwarg, e.g.: `cmap='scicm.Stone'`.
Reversed versions of each colour map follow the same syntax as _matplotlib_, e.g., `cmap='scicm.Stone_r'`.
Our diverging colour maps are unique in that they have duplicated access to their reverse forms, enabled by the fact that they are symmetric in lightness, with `cmap='scicm.BkR_r'` being equivalent to `cmap='scicm.RkB'`.
While perhaps not necessary, we believe this is better than trying to remember which was the correct order for the colours, and yes, `cmap='scicm.RkB_r'` is the same as `cmap='scicm.BkR'`.
The colour map objects are also accessible through the `scicm.cm` submodule, e.g., `scicm.cm.Stone` returns the colour map object for the Stone colour map.
The following code snippet shows this different call methods in practise:

```

```


<p align="center">
    <img src="https://raw.githubusercontent.com/MBravoS/scicm/devel_matias/images/logo.png" width="300">
</p>

## Using the colour map manipulation tools
