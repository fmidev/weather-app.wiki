Weather page contains next 12 hours hourly forecast, 10-day forecast and Observations.

## Next hour's forecast
![next hours forecast](images/ui/weather_next_hours.jpg)

Next hour's forecast -section show weather forecast for the next full hour for the selected location as well as a sideways scrollable hourly forecasts
for the next 11 hours. Feels like person has different appearances depending on weather parameter values as well as time of the year.

Section has background image which represent the next hour's weather. There are also buttons for locating to user's current location search for location
(clicking location name also opens location search).

## 10-day forecast

Forecast can be

### Table format
![10day forecast](images/ui/weather_10-day_forecast.jpg)

10-day forecast has options to visualize values in a table or graph. On the header panel updated time shows when model was last updated. User can also open a 
settings bottom panel to select which parameters are visualized. Info-button opens a bottom slider panel which show information about parameters.

There are also **precipitation indicators** below precipitation amount which indicate precipitation intensity for each hour. Light rain in on blueish colors,
moderate rain yellow and green, heavy rain is on orange and red. Past time is visualized on grey.

![10day forecast hourly values](images/ui/weather_10-day_forecast_hourly.jpg)

User can click a day from the 10-day forecast to open hourly values for that day. Hourly values are shown in a table. User can scroll table sideways to see different hours or
click hour intervals to move table to certain hours. < > -buttons on both sides of the selected day can be used to select previous or next day.

### Graph format
![10day graph format](images/ui/weather_10days_graph.jpg)

Graph format visualizes data in different graphs. User can choose which parameters are visualized. When graph format is selected, 
parameter selector and info button are both disabled.

_**Parameter selectors**_ are used to select which parameters are visualized in the graph. Some parameters are visualized in the same graph and some are in 
own graphs. Selectors are scrollable sideways if there is more that can be fitted to the screen. Changing selected parameter does not affect visible timeline.

## Warnings
![warnings](images/ui/weather_warnings.jpg)

Warnings -section shows next 5 days warning summary for the selected location. Number of warnings is shown as well as highest severity. Clicking the section opens
warnings -page.

## Meteorologist's outlook
![meteorologist outlook](images/ui/weather_meteorologist_outlook.jpg)

Meteorologist's outlook -section shows short text about upcoming weather situation written by FMI meteorologists. Text is only available in finnish.

## Day length and moon phase
![day length and moon phase](images/ui/weather_length_of_day_and_moon_phase.jpg)

Day length and moon phase -section shows sunrise and sunset times for the selected location as well as current moon phase.

## Observations
![observations](images/ui/weather_observations.jpg)

Observation section shown latest value as well as observations from several days in graph or list format. User can select observation station from
the dropdown list. First on the list are AWS-stations and then other type of stations if less than 10 AWS-stations. Max number of stations on 
the list is 8 and only stations closer than 50km is shown in the list. However, if there are less than 5 stations, additional stations further than 50km 
can be added until minimum of 5 stations is filled.

### List format
_**List**_ shows hourly observation values in list format. List is sideways scrollable if it doesn't fit.

## News
![news](images/ui/weather_news.jpg)

News section shows latest weather and science related news items. User can click a news item to open the news item in FMI website. Four latest news items are shown.
News section is only visible in finnish.
