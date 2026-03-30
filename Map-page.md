## Map

![precipitation wms-layer](images/ui/map_wms.jpg)

Map contains a map component, zoom buttons, info-button and layer selection -button. There are also controls for location selection on the top.

_**Map component**_ is native to used device. So it looks different on IOS and Android for example. Map can be zoomed in/out and panning works too. 
Chosen location is visualized on the map as a pin.

Map section is used to visualise selected map layer in certain time. Map data can be observation data from weather radars or 
it can be forecast data from a weather model. 

![timeseries wms-layer](images/ui/map_timeseries.jpg)

There is also a Timeseries-type of layer. It loads [timeseries data](https://github.com/fmidev/smartmet-plugin-timeseries)
for certain locations and visualises them on map for the selected time.

_**Zoom buttons**_ are used to zoom in and out. Pinch zoom works as well.

_**Info-button**_ opens a bottom slider panel which shows information about selected layer's data.

_**Layer selection -button**_ opens a bottom slider panel which has options to whether to visualize selected location on the map and options which layer is 
visualized on the map component. Currently only one layer can be selected at a time. Layer selection closes the slider panel.

## Time selector
Time selector has controls for starting and stopping animation as well as a time slider which shows available timesteps as well as selected time.
Visualized time is selected either with animation or manually sliding the timeslider sideways. Section also tells the user is selected (aka visualized) 
time forecast (future) or an observation (past). Forecast and observations have different data sources. Observations are past and actually measured values. 
Forecasts are from weather model which can be edited by meteorologists. Start/end times and timesteps depend on chosen layer. On some layers timestep can be 
15min and on other layers it can be one hour.

## Markdown documentation ##

### Configuration

Markdown documentation for map layers can be enabled by adding

```
    infoBottomSheet: {
      url: 'https://[url]/map_{layer}_{lang}.md',
    },
```

to map-section of DefaultConfig. Otherwise legacy documentation with React Native components is used. `{layer}` variable is map layer name, just `:` characters have to be replaced with `-` character. So for example `map_weatherapp-finland-precipitationObservations5min_en.md` is valid name for markdown documentation file. For timeseries-layer use `timeseries` as layer name.

### Syntax

Markdown document can contain markdown that [react-native-marked](https://github.com/gmsgowtham/react-native-marked) supports. There are also some special tokens for legends and icons that are rendered with custom renderer in `src/components/map/ui/MarkdownRenderer.tsx`.

Legends can be added with syntax

```
[legend:#ABF4F4,#3FA9D1,#0765B5,#0539AE,#0C03B2,#4B04ED,#983EE5,#E05FF7](heikkoa|kohtalaista|voimakasta)
```

Temperature legend can be added with syntax

```
[temperature-legend]
```

There are no options. Temperature legend colors are defined in the app and can't be changed in markdown.

Named icons that are defined in `assets/Icon.tsx` can be used with syntax `[icon:name|width|height]`, width and height are optional. For example

```
[icon:flash1] 0–15 minuuttia vanha salama\
[icon:flash2] 15–30 minuuttia vanha salama
```

and

```
[icon:wind-arrow-0|40|26] Tyyntä 0,1-1 m/s\
[icon:wind-arrow-1|40|26] Heikkoa tuulta 1-4 m/s\
[icon:wind-arrow-2|40|26] Kohtalaista tuulta 4-8 m/s\
[icon:wind-arrow-3|40|30] Navakkaa tuulta 8-14 m/s\
[icon:wind-arrow-4|40|30] Kovaa tuulta 14-21 m/s\
[icon:wind-arrow-5|40|40] Myrskyä 21-32 m/s\
[icon:wind-arrow-6|40|40] Hirmumyrskyä 32 → m/s\
```















