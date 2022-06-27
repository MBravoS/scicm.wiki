## The purpose behind SciCM

Before we present the rationale behind the colour maps included in SciCM, it's important to first establish why perceptually uniform colour maps are important for quantitative data visualisation.
This will not be an exhaustive exploration of this topic but rather a quick primer, we highly recommend the sources linked in this [Wiki's home page](https://github.com/MBravoS/scicm/wiki) for an in-depth discussion on the topic.

A good test image is the sinusoidal ramp introduced by [Kovesi (2015)](https://arxiv.org/abs/1509.03700), for which we present our example below.
This image is created from a linear plus sinusoidal function, with a modulated amplitude for the sine component.
The top panel shows this ramp at the maximum amplitude, which is 10% of the range of the linear component.
The bottom panel shows the Kovesi (2015) test image, where the amplitude is modulated along the vertical axis with a square function.
It should be clear that, along the x-axis, the expectation is for the perceived sinusoidal fluctuations to be similar, i.e., the sinusoid at the top-right corner should be perceived as having the same magnitude as in the top-left corner.

![Kovesi (2015) sinusoidal ramp](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_1.png)

A perceptually non-uniform colour map then will introduce perceptual differences between fluctuations that are numerically the same.
For the example below, we have chosen two colour maps from _matplotlib_: _nipy\_spectral_ and _magma_.
Note that the test image is flipped along the vertical axis in the top panel to provide an easier comparison with the bottom panel.
The former is among the most perceptually non-uniform colour maps included in matplotlib, while the latter is considered to be perceptually uniform.
The differences in uniformity should be clear, with _nipy\_spectral_ over-exaggerating the differences in the colour transitions while suppressing the differences elsewhere.

![Example of uniform and non-uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_2.png)

While it should now be obvious why perceptually uniform maps are important, for historical reasons the vast majority of colour maps offered in matplotlib are non-uniform.
As of _matplotlib_ v3.5.1, 78 out of 83 available colour maps are non-uniform.
This shortcoming has already been addressed by other packages, but to our knowledge only in a targeted manner.
For example, [_cmocean_](https://github.com/matplotlib/cmocean) provides a good variety of oceanographic-centric colour maps, and [_CMasher_](https://github.com/1313e/CMasher) has focused on providing uniform alternatives to _matplotlib_'s "miscellaneous" colour maps (which includes the now-infamous _jet_).

While uniform colour maps are the most appropriate for the visualisation of quantitative data, this does not mean that any two uniform maps provide the same visualisation of a given data set.
The following images show as examples the same data visualised with two colour maps: the _grayscale_ colour map from _cmocean_ and the _chroma_ colour map from _CMasher_.
Our choice is not arbitrary, a greyscale is by definition the most "featureless" colour map possible, while _chroma_ was constructed with a strong change in hue as a function of lightness.
The result is that changes in _chroma_ lead to the perception of different regions in the data that do not exist in _grayscale_. This is not to suggest that _grayscale_ is the better colour map, but rather that different uniform colour maps can still lead to different interpretations.

![The effect of hue in uniform colour maps #1](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_3.png)

![The effect of hue in uniform colour maps #2](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_4.png)

## Monochromatic colour maps

It is our view that the choice of a uniform colour map should be an informed one, where the author consciously chooses one that fairly highlights the relevant aspects of the data, without misleading the reader by accentuating certain value ranges in the data.
The majority of available packages have been designed to replace legacy non-uniform colour maps, which has led to a relative sparsity of colour maps with small hue/chroma variations.
This is one of the main design goals for _SciCM_: to increase the selection of "featureless" colour maps, which are those from the set of _[Monochromatic](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps)_ colourmaps and their _[Soft](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps)_ variants in _SciCM_.
Below we show an example from each set, _[Blue](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmblue)_ and _[SoftBlue](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftblue)_.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_5.png)

The main difference between the two sets of colour maps is the dynamic range of lightness, with the _[Monochromatic](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps)_ colour maps spanning a broader range than the _[Soft](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps)_ colour maps.
From the figure above it should be clear that a wider dynamic range leads to a more perceptible difference between small fluctuations.
Furthermore, the data used for the figure below contains a small amount of per-pixel scatter, which is less noticeable with _[SoftBlue](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftblue)_ than _[Blue](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmblue)_.
Hence, for simple visualisations, it is recommended to pick a colour map from the _[Monochromatic](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps)_ set over one from the _[Soft](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps)_ set.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_6.png)

The main purpose of the _[Soft](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps)_ set is to serve as an alternative to the _[Monochromatic](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps)_ colour maps for which is easier to draw lines on top.
The decreased dynamic range, combined with a reduction in chroma, means that there is a good variety of colours to choose from for drawing additional contours and markers on top.
The figure below shows an example with a set of black contours drawn on top of _[Blue](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmblue)_ and _[SoftBlue](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftblue)_, from which it is clear where the trade-off is being made.
While a somewhat similar effect can be reached through alpha compositing (i.e., passing `alpha!=1` to the colour map object), this process is by definition non-linear in _L\*a\*b\*_/_L\*C\*h°_ space (the spaces that linearise uniform colour maps), so it is guaranteed to produce a non-uniform visualisation.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_7.png)

## Bichromatic colour maps

While the previous colour maps are designed to only small hue changes, there might be situations in which creating a larger visual contrast between high and low values would be justified.
Such cases are the main motivation for the _[Bichromatic](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps)_ and _[Bichromatic (grey middle point)](https://github.com/MBravoS/scicm/wiki/Bichromatic-(grey-midpoint)-colour-maps)_ colour map sets.
For the former, each colour map starts at one hue and ends at one of the neighbouring ones, which we have broadly defined in the _a\*b\*_/_C\*h°_ plane as blue-purple-magenta-red-orange-yellow-green-teal-blue.
These colour maps have been designed such that the transition roughly lies at the middle of the colour map.
The colour maps of the _[Bichromatic (grey middle point)](https://github.com/MBravoS/scicm/wiki/Bichromatic-(grey-midpoint)-colour-maps)_ set offer a more precise transition, as they have been created using the diverging-continuous colour map type in _viscm_.
This ensures that the transition between one hue to the other lies exactly at the half of the colour map, with this transition point being a grey value (_a\*=b\*=0_ or _C\*=0_).
The following figures show examples from each of these colour maps sets.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_8.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_9.png)

## Diverging colour maps

A subset of the previous case are situations in which the data has one known critical value, in which case one might desire to display a sharper transition in the colour map.
Such a sharp feature will introduce some level of non-uniformity to the colour map, which is the main trade-off of these colour maps (hence why we recommend their use in only specific cases).

First, we offer two related colour map sets: _[Diverging (black middle point)](https://github.com/MBravoS/scicm/wiki/Diverging-(black-midpoint)-colour-maps)_ and _[Diverging (white middle point)](https://github.com/MBravoS/scicm/wiki/Diverging-(white-midpoint)-colour-maps)_.
These two are non-uniform in that they are not monotonic in lightness, i.e., from 0 to 0.5 they decrease/increase in lightness, switching to increasing/decreasing from 0.5 to 1.
_viscm_ offers a control over how close to lineal values close to the middle point are, for which we have opted for the highest value (i.e., ensure linearity close to transition).
In our opinion, this is the only general choice, as choosing any degree of of non-linearity in the transition implies an assumption of how trustworthy small fluctuations around the middle point are (how much to hide those differences).
An important aspect of these sets is that they depend on hue to distinguish each half, which makes them unreadable for people with monochromatic vision, though the included selection in _SciCM_ retains some level of distinction for most/all types of green-red colour blindness.

Another option is colour maps that retain linearity in lightness but instead feature large discontinuity in the _a\*b\*_/_C\*h°_ plane.
Such a colour map has the benefit of being unambiguous for any type of colour blindness, though the difference between each half may disappear. 
These colour maps are part of the _[Diverging](https://github.com/MBravoS/scicm/wiki/Diverging-colour-maps)_ set in _SciCM_.
As with the other two diverging colour map sets in _SciCM_, all of the colour maps included in the _[Diverging](https://github.com/MBravoS/scicm/wiki/Diverging-colour-maps)_ set have been chosen to retain a good level of perceptual separation for green-red colour blindness.
The figure below shows blue-red colour map examples from the _[Diverging](https://github.com/MBravoS/scicm/wiki/Diverging-colour-maps)_ and _[Diverging (black middle point)](https://github.com/MBravoS/scicm/wiki/Diverging-(black-midpoint)-colour-maps)_ sets.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_10.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_11.png)

## Segmented colour maps

We use a similar approach to produce a set of more niche colour maps, using discontinuities in the _a\*b\*_/_C\*h°_ plane to clearly demark specific values.
All but one of the colour maps in the _[Segmented](https://github.com/MBravoS/scicm/wiki/Segmented-colour-maps)_ set are mixes of the _[Stone](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmstone)_ colour map with the rest of the _[Monochromatic](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps)_ set, which is done in such a way that the colour maps transition to grayscale at a value of 0.2, and then back to colour at a value of 0.8, highlighting the lower and upper quintile of the value range (named _colour2080_).
We note that this choice is highly arbitrary, with other obvious choices being grayscales spans of 0.1-0.9 (upper and lower deciles) and 0.16-0.84 (>1 sigma from a normal distribution centred at 0.5).
The user should choose which one fits its purpose the better, we only provide this particular choice for convenience.
We also provide a more complex segmented colour map, _[Quartile](https://github.com/MBravoS/scicm/wiki/Segmented-colour-maps#scicmcmquartile)_, in which the range is evenly divided in four colour segments, the order of which has been chosen so that the colour map remains fully readable for green-red colour blind people.
The following figures show two examples from this set.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_12.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_13.png)

We should also remark that these colour maps highlight percentiles of the *range of the values*, not percentiles of the *value distribution*.
To illustrate this point, the following figure shows on the left the 2D histogram of a symmetric 2D Normal distribution, from which it should be clear that the number of bins in the upper quartile (yellow) is significantly smaller than those in the lower quartile (purple).
By performing a histogram equalisation to this data it is possible to visualise the quartile distributions of the bins, but we note that now the colour map doesn't reflect the true density of the distribution, just the relative ranking of the bins.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_14.png)

## Miscellaneous colour maps

The final set of colour maps included in _SciCM_ is a collection for a variety of niche uses.

### Cyclic colour maps

Cyclic colour maps produce the same colour for values 0 and 1, which is particularly useful when visualising data that is cyclic in nature (e.g., angles).
Such maps are commonly non-uniform, as only cyclic maps with a fixed lightness for all values (i.e., an isoluminant map), which would decrease the usability of the maps. 
_SciCM_ includes two cyclic colour maps, _[Day](https://github.com/MBravoS/scicm/wiki/Miscellaneous-colour-maps#scicmcmday)_ and _[Night](https://github.com/MBravoS/scicm/wiki/Miscellaneous-colour-maps#scicmcmnight)_, inspired by _twilight_ and _twilight\_shifted_ from _matplotlib_ but without the dead zone near the middle.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_15.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_16.png)

### Polychromatic colour maps

While not the focus of _SciCM_, we include a small set of "jet-like" uniform colour maps.
The dynamic range of these colour maps is smaller than the _[Monochromatic](https://github.com/MBravoS/scicm/wiki/Monoch-colour-maps)_, _[Bichromatic](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps)_, and _[Bichromatic (grey middle point)](https://github.com/MBravoS/scicm/wiki/Bichromatic-(grey-midpoint)-colour-maps)_, in an effort to maximise the chroma for all values.
These colour maps are best used for colouring markers or lines.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_17.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_18.png)

### Isoluminant colour maps

The last members of the _[Miscellaneous](https://github.com/MBravoS/scicm/wiki/Miscellaneous-colour-maps)_ set are two isoluminant maps: _[iso\_1](https://github.com/MBravoS/scicm/wiki/Miscellaneous-colour-maps#scicmcmiso_1)_ and _[iso\_2](https://github.com/MBravoS/scicm/wiki/Miscellaneous-colour-maps#scicmcmiso_2)_.
These colour maps offer no change in lightness, hence small fluctuations in value become significantly hard to spot.
We highlight this lower of the two following figures, where the only difference between the left and right panels is the addition of small random fluctuations on the right.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_19.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_20.png)

These colour maps are best used in combination with relief shading, as the fixed lightness of the colour map makes the shading unambiguous.
In contrast, colour maps with lightness gradients can become hard to read, as a light area could be either due to the relief shading or a light colour from the map.
We demonstrate a worst-case scenario on the left of the figure below, where the chosen colour map makes both shading and colour hard to read.
In contrast, the panel on the right highlights the clarity provided by an isoluminant colour map.

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_21.png)

While not meant as a guide, the Jupyter notebook used to generate these examples is included in the [SciCM repository](https://github.com/MBravoS/scicm/blob/v0.9.0/images/Documentation_images.ipynb).