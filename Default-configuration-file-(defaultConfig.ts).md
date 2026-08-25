## Default configuration aka defaultConfig.ts
Default configuration is included in the app, but most settings can be overrided by dynamic configuration file somewhere in internet.

| Parameter | Value type | Description | DynamicConfig override
| --- | --- | --- | --- |
| dynamicConfig | Object (see below) | Dynamic config settings. | No |
| location | Object (see below) | Default location settings. | Yes |
| map | Object (see below) | Map -view settings. | Yes |
| weather | Object (see below) | Weather -view settings. | Yes |
| warnings | Object (see below) | Warnings -view settings. | Yes |
| settings | Object (see below) | Settings -view settings. | Partly, not for `dateTime` |
| announcements | Object (see below) | Application announcements -settings. | Yes |
| socialMediaLinks | Object (see below) | Social media -settings. | Yes |
| unresolvedGeoIdErrorMessage | Object ( see below) | Object key is language code and value is an Object which defines error message which is shown when fetching forecasts outside service area. | Yes |
| onboardingWizard | Object (see below) | Onboarding wizard -settings. | No |
| feedback | Object (see below) | Feedback -settings. | Yes |
| news | Object (see below) | News -settings. | Yes |
| analytics | Object (see below) | Analytics -settings | Yes |

### dynamicConfig
| Parameter | Value type | Description |
| --- | --- | --- |
| enabled | Boolean | Is dynamic configuration in use? It will override every defined setting in default config. |
| apiUrl | String (url) | Location of the dynamic configuration |
| interval | Integer | How often (in minutes) dynamic config url is being checked. |

### location
| Parameter | Value type | Description |
| --- | --- | --- |
| source | 'smartmet' or 'json' | geolocation source, Smartmet Server or json files from assets |
| default | Object (see below) | Settings for the default location where user is located to when opening application. |
| apiUrl | String (url) | Location where search queries are made to. Autocomplete or similar. |
| keyword | String | Keyword which is used in FMI's Smartmet Server queries. |
| maxRecent | Integer | How many recent locations are shown in app's search history. |
| maxFavorite | Integer | How many favorite locations user can save. |
| maxDistance | Integer | How distant geolocation name can be used for location instead of showing coordinates |
| useInKeyword | Boolean | Returns only keyword locations for coordinates, by default locations having configured features are returned. Default false. |

#### default
| Parameter | Value type | Description |
| --- | --- | --- |
| name | String | Location name. For example in "Stockholm, Sweden" Stockholm is location name. |
| area | String | Area name. For example in "Stockholm, Sweden" Sweden is area name. |
| lat | Double | Latitude of the location. Used in centering of the map. |
| lon | Double | Longitude of the location. Used in centering of the map. |
| id | Integer | ID of the location. Used in TODO: |
| country | String | Country code for the location. Used in TODO: |
| timezone | String | Timezone for the location. Used in TODO: |

### map
These settings are used in Map -view.
| Parameter | Value type | Description |
| --- | --- | --- |
| updateInterval | Integer | How often (in minutes) map data is being refetched. |
| sources | Object (see below) | Data layer data source settings. |
| layers | Array (see below) | Settings for each data layer. |
| infoBottomSheet | Object | Object containing `url` attribute for markdown file on the internet. Markdown should contain documentation for specific layer. |

#### sources
| Parameter | Value type | Description |
| --- | --- | --- |
| XXX | String | XXX is name of the data source and value is url to this datasource. |

#### layers
Layers is an array which contain Objects for each layer. This layer-object is described below.
| Parameter | Value type | Description |
| --- | --- | --- |
| id | Integer (unique) | ID of the layer. For example 1. |
| type | String | Type of layer. Possible values: WMS or Timeseries. Used in how datalayer is handled. |
| name | Object | Name of the layer for each language. Language as key and localized value as value. For example "en: 'Observed and forecasted precipitation, Finland'". |
| sources | Array (see below) | Datasource settings for observations and forecasts. |
| times | Object (see below) | Layer's time settings. |
| tileSize | Integer or Object (see below)  | Tilesize in pixels. |
| tileFormat | String | Image format for tiles, usually png, webp or pbf. |
| mvt | Object (see below) | Vector tile settings. |

##### sources
| Parameter | Value type | Description |
| --- | --- | --- |
| source | String | Which datasource setting is used. Defined in map.sources.XXX. Use XXX as value. |
| type | String | Either 'observation' or 'forecast'. |
| layer | String | Layer's id in dataquery to datasource. Only for WMS-type. |
| customParameters | Object | Possible custom parameters to Geoserver etc. Possible parameters depend on used service. Only for WMS-type of source. |
| times | Object (see below) | Timestep settings for the time selector. |
| parameters | Array | Array of parameters as Strings. Only for Timeseries-type. |
| keyword | Array of keywords as Strings. Only for Timeseries-type. |

##### times
| Parameter | Value type | Description |
| --- | --- | --- |
| timeStep | Integer | Timestep of the layer in minutes. |
| observation | Integer | Number of timesteps for observations. |
| forecast | Integer | Number of timesteps for forecasts. |

##### tileSize
| Parameter | Value type | Description |
| --- | --- | --- |
| android | Integer | tileSize in pixels for Android, prefer 256. |
| ios | Integer | tileSize in pixels for iOS, prefer 1024 (smaller sizes seem to cause flickering in animation). |

##### mvt

| Parameter | Value type | Description |
| --- | --- | --- |
| value | String | Name of the feature that is used to display values over the map |
| valueAccuracy | Integer | Accuracy of the value, for example 0 means rounding to integer value |
| windDirection | String | Name of the feature that is used to display wind arrows over the map |
| windDirectionFix | Integer | Allows to fix wind arrow rotation for non-standard wind arrow images |
| style | Boolean | Should download mapbox styles or not, false disables mapbox styles. Some layers may not have any styles. |
| maxZoom | Integer | Limits vector tiles for certain zoom level, useful if there is no benefit to download tiles for deeper zoom levels. |

### weather
These settings are used in Weather -view.
| Parameter | Value type | Description |
| --- | --- | --- |
| layout | String | "default" or "fmi", "default" shows the legacy forecast UI and "fmi" new forecast UI with weather backgrounds  |
| apiUrl | String (url) | URL where timeseries queries are made to. |
| useCardinalsForWindDirection | boolean | Are wind directions rounded to cardinals (NW, N, NE...) or is 1 degree accuracy used. |
| forecast | Object (see below) | Settings for forecasts. |
| observation | Object (see below) | Settings for observations. |
| meteorologist | Object (see below) | Settings for meteorologist snapshot (text forecast) |

#### forecast
| Parameter | Value type | Description |
| --- | --- | --- |
| updateInterval | Integer | How often forecast data is refreshed. |
| timePeriod | String or number | TODO: needs more information... |
| data | Object (see below) | Define which parameters are fetched from which producer |
| defaultParameters | Array | Which parameters are visible by default. Array values are same as data-object's parameter names. |
| excludeDayDuration | Boolean | Exclude length of day section. |
| excludePolarNightAndMidnightSun | Boolean | Exclude polar night and midnight sun -section. |

##### data
| Parameter | Value type | Description |
| --- | --- | --- |
| producer | String | Name of the Timeseries producer |
| parameters | Array | Array of parameter names |

#### observation
| Parameter | Value type | Description |
| --- | --- | --- |
| enabled | Boolean | Is observations -section enabled? |
| updateInterval | Integer | How often observation data is refreshed |
| numberOfStations | Integer | How many stations are shown in station selector at max |
| producer | Object (see below) | Producer settings |
| timePeriod | How far into history we'll show observations | |
| parameters | Array | Array of parameter names |

##### producer
| Parameter | Value type | Description |
| --- | --- | --- |
| FI | String | Producer name for locations on Parameter -country code |
| default | String | Producer name for other locations which are not defined. |

#### meteorologist
| Parameter | Value type | Description |
| --- | --- | --- |
| url | String | API url where meteorologist snapshot text is fetched |
| updateInterval | Integer | How often snapshot text is updated |

### warnings
| Parameter | Value type | Description |
| --- | --- | --- |
| enabled | Boolean | Is Warnings-page enabled |
| useCapView | Boolean | Use CAP -warnings UI or not |
| updateInterval | Integer | How often warnings are refreshed |
| webViewUrl | String | URL to the SmartAlert Client |
| apiUrl | Object | URL to Warnings backend for each language. Use lang code as key and url as value. |

### settings
| Parameter | Value type | Description |
| --- | --- | --- |
| languages | Array | Array of language code Strings |
| units | Object | Object which units (String "m/s" for example) are used for temperature, precipitation, wind and pressure. |
| clockType | Integer | 24 or 12 hour clock |
| dateTime | Object | Language specific localization for date and time formats. DynamicConfig override not possible. |
| themes | Object | Object for enabling light and dark -themes. Key light/dark and value Boolean. |
| markdown | Object | Object with keys `termsOfUse`, `aboutTheApplication`, `accessibility` and Boolean values for keys. Used to enable markdown documentation for the specific UI. |

### announcements
| Parameter | Value type | Description |
| --- | --- | --- |
| enabled | Boolean | Are announcements enabled |
| updateInterval | Integer | How often announcements are refreshed |
| api | Object | Object for setting announcement API URL for each supported language. Object key is language code and value is API URL. |

### socialMediaLinks
| Value type | Description |
| --- | --- |
| Array (see below) | Array of Objects defining social media links |

#### Object for social media links
| Parameter | Value type | Description |
| --- | --- | --- |
| name | String | Name of the social media platform |
| icon | String | Icon name |
| appUrl | String | App url for the account. For example: instagram://user?username=ilmatieteenlaitos |
| url | String | URL to the account at the social media platform |

### unresolvedGeoIdErrorMessage
| Parameter | Value type | Description |
| --- | --- | --- |
| title | String | Title of the error message |
| additionalInfo | String | Error message |

### onboardingWizard
| Parameter | Value type | Description |
| --- | --- | --- |
| enabled | Boolean | Is onboarding wizard enabled |

### feedback
| Parameter | Value type | Description |
| --- | --- | --- |
| enabled | Boolean | Is feedback enabled |
| email | string | Email address where feedback is sent |
| subject | Object | Object key is language code and value is title for feedback email. |

### news
| Parameter | Value type | Description |
| --- | --- | --- |
| enabled | Boolean | Are news enabled |
| apiUrl | Object | URL to News API for each language. Use lang code as key and url as value. |
| numberOfNews | Integer | Number of news fetched and displayed |
| updateInterval | Integer| Update interval in minutes |
| outdated | Integer | Number of days when news are considered outdated and not displayed for the user. Value 0 means that news doesn't exprire. |

### analytics
| Parameter | Value type | Description |
| --- | --- | --- |
| enabled | Boolean | Are analytics enabled |
| siteId | Object | Language specific site ids, for example `fi: 22` |
| url | String | Matomo endpoint url |