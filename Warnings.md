# Warnings
> This wiki-page is describing Warnings-page which visualizes CAP-warnings. CAP-warnings will be used in international version. App version 3.x.x 
> uses different warnings user interface and it's not defined in this project.

Warnings -view visualizes warnings on a map. Warnings are parsed from CAP-format aka Common Alerting Protocol.

## User interface
UI shows warnings in two sections: map view and text listing.

### Common controls
#### Datasource selectors
On the top of the map view there are controls for selecting which warning datasource is shown in map and text list. Datasources are defined in configuration 
file. 

#### Last updated
The date when warnings were last updated is shown.

#### Show legend
Information button opens legend panel.

### Map view
Map view shows parsed warning objects on map. Background map is using native map libraries. If user is located to a certain 
location by locate -function or by searching a location, that location is shown on the map.

#### Date selectors
User can select which date's warnings are shown from the day selector. Each day selector show date of week in short format, date in localized format
which is selected in app settings. There is also a bar in the day selector which shows worst case warning coloring for each 6 hour timestep during that day.
Changing date will show selected date's warnings in map view. Number of dates is can be 1-n. Date selector panel is scrollable if there is more dates that 
can fit on the screen.

#### Warning selectors
There are selectors for each warning type so user can select which type of warnings are shown on the map. Warning selectors are shown in single left aligned 
line which is scrollable in case all selectors don't fit on screen.

### Text list
Text list shows warnings for selected datasource for the next X days (number of days is defined in configuration). Warnings are show in category list where 
worst case warning is on the top. Otherwise warnings are in alphabetical order starting from A. User can expand category type to show more information about 
that category.

### Legend
Legend panel opens from info-button and slides open from bottom of the screen. Panel lists all possible warning colors with descriptions. Possible examples 
are configured in configuration. Only icons of warnings which are included in the CAP-message are listed. Warning icon description listings show icon and 
its localized description and these listings are configured in configuration file.

## Configuration options
Each configuration file is in JSON-format.

### Common configs
| Parameter | Value type | Default value | Mandatory | Description |
| --- | --- | --- | --- | --- |
| map_height | integer | X | true | Defines the height of the map view in pixels. |
| default_datasource_index | integer | 0 | false | Which datasource is selected as default |
| show_selectors | boolean | true | false | Is datasource selectors shown? Can't change datasource from UI if false. |

### Datasource selector
| Parameter | Value type | Default value | Mandatory | Description |
| --- | --- | --- | --- | --- |
| id | integer | 0 | true | Define datasource ID which can be used when referring to a datasource. Must be unique. |
| name_[lang] | String | FI | true | Localized button name where lang is language code. For example FI for finnish. Multiple languages can be configured. |
| url | String | TODO | true | CAP datasource url with parameters. Description of url options below. |
| url_icons | String | TODO | true | Datasource for used icons. Description of url options below. |
| visible | boolean | true | false | Is button visible or not in UI. If invisible, it can't be selected. |

CAP datasource url options: TODO
CAP icons datasource url options: TODO

### Legend panel
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| warning_severities | Array (see below) | true | Lists all possible severities in localized format |
| warning_severities_example | Array (see below) | false | Show examples of different warning severities |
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
| example | Array (see below) | true | Example config |
This table describes warning_severities_example -parameter used in Legend panel.

##### Example
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| severities | Array (length 4, see below) | true | List of severity levels for each 6 hour period. |
| description | String | Mandatory | Text which describes example's severity levels. |
This table describes example -parameter used in Warning severities example

###### Severities
| Parameter | Value type | Mandatory | Description |
| --- | --- | --- | --- |
| level | Integer | true | One of the severity levels described in Warning severities. |
This table describes severities -parameter used in Example.

#### Warning icon legends
Each warning icon needs to be listed so warning icon is shown with first warning level color above no warnings -level. There also  needs to be a short 
description of the warning. "No active warnings" -text is shown if there are no warnings listed. If datasources use different icons, define icon listing for 
each datasource with different icons.

Example:
TODO: image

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

### Map view
### Text list

## Links
CAP format definition: http://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html
