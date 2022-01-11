## The purpose behind SciCM

Before we present the design logic behind the colour maps included in SciCM, it's important to first establish why perceptually uniform colour maps are important for quantitative data visualisation.
This will not be an exhaustive exploration of this topic but a quick primer, we highly recommend the sources linked in this [Wiki's home page](https://github.com/MBravoS/scicm/wiki) for a in-depth view on the topic.

A good test image is the sinusoidal ramp introduced by [Kovesi (2015)](https://arxiv.org/abs/1509.03700), for which we present our example below.
This image is created from a linear plus sinusoidal function, with a modulated amplitude for the sine component.
The top panel shows this ramp at the maximum amplitude, which is 10% of the range of the linear component.
The bottom panel shows the Kovesi (2015) test image, where the amplitude is modulated along the vertical axis with a square function.
It should be clear that, along the x-axis, the expectation is for the perceived sinusoidal fluctuations to be the similar, i.e., the sinusoidal at the top-right corner should be perceived as to be of the same magnitude as in the top-left corner.

![Kovesi (2015) sinusoidal ramp](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_1.png)

A perceptually non-uniform colour map then will introduce perceptual differences between fluctuations that are numerically the same.
For the example below we have chosen two colour maps from _matplotlib_: nipy_spectral and magma.
Note that we have flipped the test image along the vertical axis for the top panel, to provide an easier comparison with the bottom panel.
The former is among the most perceptually non-uniform colour maps included in matplotlib, while the latter is among those that are perceptually uniform.
The differences in uniformity should be clear, with nipy_spectral exaggerating the differences in the colour transitions while suppressing the differences elsewhere.

![Example of uniform and non-uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_2.png)

While it should now be obvious why perceptually uniform maps are important, for historical reasons the vast majority of colour maps offered in matplotlib are non-uniform.
As of _matplotlib_ v3.5.1, 78 out of 83 available colour maps are non-uniform.
This shortcoming has already been addressed by other packages, but to our knowledge only in a targeted manner.
For example, [_cmocean_](https://github.com/matplotlib/cmocean) provides a good variety of oceanographic-centric colour maps, and [_CMasher_](https://github.com/1313e/CMasher) has focused on providing uniform alternatives to _matplotlib_'s "miscellaneous" colour maps (which includes the now-infamous jet).

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_3.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_4.png)

## Monochromatic colour maps

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_5.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_6.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_7.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_8.png)

## Bichromatic colour maps

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_9.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_10.png)

## Diverging colour maps

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_11.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_12.png)

## Segmented colour maps

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_13.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_14.png)

## Miscellaneous colour maps

### Cyclic colour maps

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_15.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_16.png)

### Polychromatic colour maps

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_17.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_18.png)

### Isoluminant colour maps

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_19.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_20.png)

![The effect of chroma in uniform colour maps](https://raw.githubusercontent.com/MBravoS/scicm/master/images/use_examples/documentation_example_21.png)