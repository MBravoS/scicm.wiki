## Colour map manipulation tools

[scicm.tools](https://github.com/MBravoS/scicm/wiki/scicm.tools)
* [scicm.tools.crop](https://github.com/MBravoS/scicm/wiki/scicm.tools#scicmtoolscropcmapinvmin00vmax10name_newcmapnone-source)
* [scicm.tools.stitch](https://github.com/MBravoS/scicm/wiki/scicm.tools#scicmtoolsstitchcmapinlistvlimstpointsname_newcmapnewcmap-source)
* [scicm.tools.merge](https://github.com/MBravoS/scicm/wiki/scicm.tools#scicmtoolsmergecmapinlisttpointsname_newcmapnewcmap-source)

## Colour maps
Each of the pages contains two figures for the corresponding colour map. The first figure shows four different representative example uses of the colour map, and the second shows the _viscm_ visualisation for the map (for assessment of linearity and colourblind-friendliness).

| [Monochromatic](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps) | [Soft](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps) | [Bichromatic](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps) | [Bichromatic (grey midpoint)](https://github.com/MBravoS/scicm/wiki/Bichromatic-(grey-midpoint)-colour-maps) |
| --- | --- | --- | --- |
| [Blue](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmblue)    | [SoftBlue](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftblue)    | [B2P](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps#scicmcmb2p) | [BgreyY](https://github.com/MBravoS/scicm/wiki/Bichromatic-(grey-midpoint)-colour-maps#scicmcmbgreyy) |
| [Cyan](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmcyan)    | [SoftGreen](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftgreen)   | [B2T](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps#scicmcmb2t) | [PgreyG](https://github.com/MBravoS/scicm/wiki/Bichromatic-(grey-midpoint)-colour-maps#scicmcmpgreyg) |
| [Green](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmgreen)   | [SoftMagenta](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftmagenta) | [G2Y](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps#scicmcmg2y) | [RgreyB](https://github.com/MBravoS/scicm/wiki/Bichromatic-(grey-midpoint)-colour-maps#scicmcmrgreyb) |
| [Magenta](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmmagenta) | [SoftOrange](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftorange)  | [M2R](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps#scicmcmm2r) | [TgreyM](https://github.com/MBravoS/scicm/wiki/Bichromatic-(grey-midpoint)-colour-maps#scicmcmtgreym) |
| [Orange](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmorange)  | [SoftPurple](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftpurple)  | [O2Y](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps#scicmcmo2y) |        |
| [Purple](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmpurple)  | [SoftRed](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftred)     | [P2M](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps#scicmcmp2m) |        |
| [Red](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmred)     | [SoftTeal](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftteal)    | [R2O](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps#scicmcmr2o) |        |
| [Stone](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmstone)   | [SoftYellow](https://github.com/MBravoS/scicm/wiki/Soft-colour-maps#scicmcmsoftyellow)  | [T2G](https://github.com/MBravoS/scicm/wiki/Bichromatic-colour-maps#scicmcmt2g) |        |
| [Teal](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmteal)    |     |             |        |
| [Yellow](https://github.com/MBravoS/scicm/wiki/Monochromatic-colour-maps#scicmcmyellow)  |     |             |        |

| Diverging (black midpoint) | Diverging (white midpoint) | Segmented | Miscellaneous |
| --- | --- | --- | --- |
| BkG | BwG | Blue2080    | iso1     |
| BkO | BwM | Green2080   | iso2     |
| BkR | BwO | Magenta2080 | Day      |
| BkT | BwR | Orange2080  | Night    |
| BkY | GwM | Purple2080  | Garnet   |
| GkM | GwP | Red2080     | Ripe     |
| GkP | PwM | Teal2080    | Tropical |
| OkM | RwM | Yellow2080  |          |
| PkM | RwP | Quartile    |          |
| PkO | TwG |             |          |
| PkR | TwO |             |          |
| PkY | TwR |             |          |
| TkG |     |             |          |
| TkO |     |             |          |
| TkP |     |             |          |
| TkR |     |             |          |
| TkY |     |             |          |
| YkB |     |             |          |
| YkM |     |             |          |
