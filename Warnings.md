# Warnings
> This wiki-page is describing Warnings-page which visualizes CAP-warnings. CAP-warnings will be used in international version. App version 3.x.x 
> uses different warnings user interface and it's not defined in this project.

Warnings -view visualizes warnings on a map. Warnings are parsed from CAP-format aka Common Alerting Protocol.

- [User interface](#user-interface)
    * [General components](#general-components)
        + [Warning selectors](#warning-selectors)
        + [Last updated](#last-updated)
        + [Show legend](#show-legend)
    * [Map view](#map-view)
        + [Date selectors](#date-selectors)
        + [Warning type filters](#warning-type-filters)
    * [Text list](#text-list)
    * [Legend](#legend)
- [Configuration options](#configuration-options)
    * [Datasources](#datasources)
        + [Example JSON](#example-json)
    * [Selectors](#selectors)
        + [Name](#name)
        + [Zoom settings](#zoom-settings)
            - [Example JSON](#example-json-1)
    * [Legend panel](#legend-panel)
        + [Warning severities](#warning-severities)
            - [Name](#name-1)
        + [Warning severities example](#warning-severities-example)
            - [Example description](#example-description)
        + [Warning icon legends](#warning-icon-legends)
            - [Title](#title)
        + [Legend panel example JSON](#legend-panel-example-json)
- [Links](#links)

## User interface
UI shows warnings in two sections: map view and text listing.

![Warnings UI](images/warnings_fi.png)

### General components
#### Warning datasource selectors
On the top of the map view there are controls for selecting which warning datasources are shown on map and text list. Datasources are defined in configuration 
file.

![Warning datasource selectors](images/warning_ds_selectors.png)

#### Last updated
The date when warnings were last updated is shown.

![Last updated date](images/last_updated.png)

#### Show legend
Information button opens legend panel.

![Show legend panel -button](images/info.png)

### Map view
Map view shows parsed warning objects on map. Background map is using native map libraries. If user is located to a certain 
location by locate -function or by searching a location, that location is shown on the map.

![Warnings show on map](images/map_view.png)

#### Date selectors
User can select which date's warnings are shown from the day selector. Each day selector show date of week in short format, date in localized format
which is selected in app settings. There is also a bar in the day selector which shows worst case warning coloring for each 6 hour timestep during that day.
Changing date will show selected date's warnings in map view. Number of dates is can be 1-n. Date selector panel is scrollable if there is more dates that 
can fit on the screen.

![Date selection buttons](images/date_selectors.png)

#### Warning type filters
There are selectors for each warning type so user can select which type of warnings are shown on the map. Warning selectors are shown in single left aligned 
line which is scrollable in case all selectors don't fit on screen.

![Buttons for filterin warnings on map](images/type_filters.png)

### Text list
Text list shows warnings for selected datasource for the next X days (number of days is defined in configuration). Warnings are show in categories where 
worst case warning is on the top. Otherwise warnings are in alphabetical order starting from A.

Each warning category is an accordion which can be opened of closed. While closed, category icon is shown with highest severity. Each day is visualized so 
it shows when warnings of that category are valid. Warning category name and validity is also in text format. When category accordion is open, it lists all 
warnings which are valid in visualized period (in the picture it's 5 days). Warnings are listed in chronological order starting from earliest warning. More 
information (description etc) is shown for each warning.

![Warning in text format](images/text_view.png)

### Legend
Legend panel opens from info-button and slides open from bottom of the screen. Panel lists all possible warning colors with descriptions. Possible examples 
are configured in configuration. Only icons of warnings which are included in the CAP-message are listed. Warning icon description listings show icon and 
its localized description and these listings are configured in configuration file.

![Legend panel UI](images/legend_panel.png)

## Configuration options
Configuration is in JSON-format.

| Parameter | Value type |  Mandatory | Description |
| --- | --- | --- | --- | 
| number_of_days | integer | false | How many days are taken into account when visualizing warnings. Default: 5. |
| map_height | integer | true | Defines the height of the map view in pixels. |
| datasources | Array (see below) | true | Define all used datasources. |
| default_datasource_index | integer | false | Which datasource is selected as default. Default value 0. |
| show_selectors | boolean | false | Is datasource selectors shown? Can't change datasource from UI if false. Default: true. |
| selectors | Array (see below) | false | Selector configurations. Default: empty list. |
This table describes configuration's first level.

### Datasources
| Parameter | Value type | Default value | Mandatory | Description |
| --- | --- | --- | --- | --- |
| id | integer | 0 | true | Define datasource ID which can be used when referring to a datasource. Must be unique. |
| url | String | TODO | true | CAP datasource url with parameters. Description of url options below. |
| url_icons | String | TODO | true | Datasource for used icons. Description of url options below. |
This table describes datasources -parameter in base configuration.

CAP datasource url options: TODO
CAP icons datasource url options: TODO

#### Example JSON
```
{
  "datasources": [{
    "id": 0,
    "name": [{
      "lang": "en",
      "value": "Finland"
    }],
    "url": "some url",
    "url_icons": "some url"
    }, {
    "id": 1,
    "name": [{
      "lang": "en",
      "value": "Sea areas"
    }],
    "url": "some url",
    "url_icons": "some url"
    }, {
    "id": 2,
    "name": [{
      "lang": "en",
      "value": "Floods"
    }],
    "url": "some url",
    "url_icons": "some url"
  }]
}
```

### Selectors
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| show_selector | boolean | false | Show selector for own location. Default: false. |
| use_datasources | Array | true | Which datasources are shown when own location selector is selected. |
| is_own_location | boolean | false | Is this selector showing located location - uses located location name. Default: false. |
| name | Array (see below) | true | Localized button name. Own location is an exception. |
| zoom_settings | Array (see below) | true | Define zoom-settings when this button is pressed. |
This table describes selectors -parameter in base configuration.

#### Name
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| lang | String | true | Language ISO code |
| value | String | true | Severity description in given ISO code |
This table describes name-parameter used in Selectors.

#### Zoom settings
TODO

##### Example JSON
```
{
  "selectors": [{
    "show_selector": true,
    "use_datasources": [0, 1, 2],
    "is_own_location": true
    }, {
    "show_selector": true,
    "use_datasources": [0],
    "name": [{
      "lang": "en",
      "value": "Finland"
    }]
    }, {
    "show_selector": true,
    "use_datasources": [1],
    "name": [{
      "lang": "en",
      "value": "Sea areas"
    }]
  }]
}
```

### Legend panel
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| warning_severities | Array (see below) | true | Lists all possible severities in localized format |
| warning_severities_example | Array (see below) | false | Show examples of different warning severities. Default: empty list. |
| warning_icon_legends | Array (see below) | true | Lists all possible warning icon legends |
This table describes Legend panel config's first level.

#### Warning severities
| Parameter | Value type | Mandatory | Unique | Description |
| --- | --- | --- | --- | --- |
| severity_level | integer | true | true | Severity level index for example. Not visible in UI. |
| name | Array (see below) | true | true | Localized name of the severity level. Is shown in UI. |
| color | String | true | true | Color code in hex for this severity. Use accessible codes! |
This table describes warning_severities -parameter used in Legend panel.

##### Name
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| lang | String | true | Language ISO code |
| value | String | true | Severity description in given ISO code |
This table describes name-parameter used in warning severities.

#### Warning severities example
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| example_index | integer | true | Index of example |
| example_description | Array (see below) | true | Example config |
This table describes warning_severities_example -parameter used in Legend panel.

##### Example description
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| severities | Array (length 4, see below) | true | List of severity levels for each 6 hour period. |
| description | String | true | Text which describes example's severity levels. |
This table describes example description -parameter used in Warning severities example

####### Severities
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| level | Integer | true | One of the severity levels described in Warning severities. |
This table describes severities -parameter used in Example.

#### Warning icon legends
Each warning icon needs to be listed so warning icon is shown with first warning level color above no warnings -level. There also  needs to be a short 
description of the warning. "No active warnings" -text is shown if there are no warnings listed. If datasources use different icons, define icon listing for 
each datasource with different icons.

| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| title | Array | true | Heading of the legend list |
| datasource_id | integer | true | Id to the datasource in datasource selector configuration. |
This table describes warning icon legends -configuration.

##### Title
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| lang | String | true | Language ISO code |
| value | String | true | Severity description in given ISO code |
This table describes title-parameter used in Datasource warnings icon legends.

#### Legend panel example JSON
```
{
  "warning_severities": [{
    "severity_level": 0,
    "name": [{
      "lang": "en",
      "value": "No danger"
    }],
    "color": "ebf9f6"
  },
  {
    "severity_level": 1,
    "name": [{
      "lang": "en",
      "value": "Potentially dangerous"
    }],
    "color": "fffb7b"
  }],
  "warning_severities_example": [{
    "severities": [{
      "level": 1
    }, {
      "level": 0
    }, {
      "level": 0
    }, {
      "level": 1
    }],
    "description": "This is just an example where first and last 6 hour period have some warning active."
  }],
  "warning_icon_legends": [{
	"title": "Warnings in land areas",
	"datasource_id": 0
  }]
}
```

## Links
- CAP format definition: http://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html
