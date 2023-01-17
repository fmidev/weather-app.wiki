# Warnings
> This page is for visualization of CAP-warnings which will be used in international version. App version 3.x.x uses different warnings user interface and 
> it's not defined in this project.

Warnings -view shows warnings on a map. Warnings are parsed from CAP-format aka Common Alerting Protocol.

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
Changing date will show selected date's warnings in map view.

#### Warning selectors
There are selectors for each warning type so user can select which type of warnings are shown on the map. Warning selectors are shown in single left aligned 
line which is scrollable in case all selectors don't fit on screen.

### Text list
Text list shows warnings for selected datasource for the next five days. Warnings are show in category list where worst case warning is on the top. 
Otherwise warnings are in alphabetical order starting from A. User can expand category type to show more information about that category.

### Legend
TODO: Only icons of warnings which are included in the CAP-message are listed.

## Configuration options
### Common controls
| Parameter | Value type | Default value | Mandatory | Description |
| --- | --- | --- | --- | --- |
| default_datasource_index | integer | 0 | false | Which datasource is selected as default |
| show_selectors | boolean | true | false | Is datasource selectors shown? Can't change datasource from UI if false. |

#### Datasource selector
| Parameter | Value type | Default value | Mandatory | Description |
| --- | --- | --- | --- | --- |
| id | integer | 0 | true | Define datasource ID which can be used when referring to a datasource. Must be unique. |
| name_[lang] | String | FI | true | Localized button name where lang is language code. For example FI for finnish. Multiple languages can be configured. |
| url | String | TODO | true | CAP datasource url with parameters. Description of url options below. |
| url_icons | String | TODO | true | Datasource for used icons. Description of url options below. |
| visible | boolean | true | false | Is button visible or not in UI. If invisible, it can't be selected. |

CAP datasource url options: TODO
CAP icons datasource url options: TODO

#### Legend panel
TODO: Legend panel needs own settings

### Map view
### Text list

## Links
CAP format definition: http://docs.oasis-open.org/emergency/cap/v1.2/CAP-v1.2-os.html
