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

Markdown documentation for map layers can be enabled by adding

```
    infoBottomSheet: {
      url: 'https://[url]/map_{layer}_{lang}.md',
    },
```

to map-section of DefaultConfig. Otherwise legacy documentation with React Native components is used. `{layer}` variable is map layer name, just `:` characters have to be replaced with `-` character. So for example `map_weatherapp-finland-precipitationObservations5min_en.md` is valid name for markdown documentation file.





