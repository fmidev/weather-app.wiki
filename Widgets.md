# iOS

## Widget types

* Small, medium and large next hours forecast widget
* Small, medium and large current day warnings widget

iOS 17 or newer is required. (valid 5.3.2026)

## Development guide

Widgets have been implemented using Swift and SwiftUI. Widgets are available in git repo https://github.com/fmidev/weather-app-ios-widgets and if will be automatically included to main project as git submodule if cloned with `--recurse-submodules` option.

To start development first install pods in iOS-directory

```
pod install
```

Open Xcode and project file

```
ios/MobileWeather.xcworkspace
```

Widget-folder includes Widget related code. Starting point is the file

```
Widget/WeatherWidgetBundle.swift
```

You can run widgets by selecting `WidgetExtension` and then pressing Play-button. You may get SpringBoard error/warning on the first time, but you can ignore it and add widget to simulator or device. Next time it should run without issues.

iOS widget includes settings that can be opened by long pressing widget. You can modify settings UI by selecting `WidgetIntents`.

# Android

## Widget types

* Small (2x1), medium (4x1) and large (4x2) next hours forecast widget. All are resizable.
* Small (2x2) and medium (4x2) current day warnings widget, 4x2 widget is resizable.

Android 12 or newer is required (valid 5.3.2026). Android 12 brings [some improvements](https://developer.android.com/about/versions/12/features/widgets) to widget development. 

## Development guide

Java and XML layouts are used to develop Android widgets. You can start development by importing Android project to Android Studio.

Widgets are available in git repo https://github.com/fmidev/weather-app-android-widgets and if will be automatically included to main project as git submodule if cloned with `--recurse-submodules` option. The directory is `android/widgets`.

Widgets are defined in

```
res/xml-v31/*_widget_provider_info.xml
```

files. When user add widgets first some `*ConfigurationActivity` is opened to define location and other settings. For example `LargeForecastWidgetConfigurationActivity.java` is opened when large forecast widget is added to home screen.

Actual widget UI is generated in `*WidgetProvider` classes. For example `LargeForecastWidgetProvider.java` provides UI for large forecast widget.

When developing widget UI it is good to notice that some Android UI components and layouts are not available for widget.

Android widgets use WorkManager to schedule widgets. This allows more flexible scheduling than defining update interval in XML that allows min. 30 min update interval.

# WidgetConfig

Widget settings are defined `widgetConfig.json` file that is located in project root. The file is linked to Android and iOS projects and both use same settings. Currently there is no DynamicConfig functionality similar to main app.


