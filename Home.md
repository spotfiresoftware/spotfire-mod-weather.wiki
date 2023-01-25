This Mod for TIBCO Spotfire® can be used to provide live weather information and 7 days forecasts. In addition to instant weather information for a location, this visualization also provides toggleable temperature (°C or °F) in local time and current weather conditions like wind, humidity, visibility and weather description.

<img src="https://community.tibco.com/servlet/rtaImage?eid=ka64z0000008Roa&feoid=00N4z000003259u&refid=0EM4z000005MpSK" alt="List Mod for TIBCO Spotfire®" width="60%">

# Installation

## Opening the visualization in TIBCO Spotfire® Analyst

1. From this repository [Releases section](https://github.com/TIBCOSoftware/spotfire-mod-weather/releases), locate and download the .mod file.
2. Drag the .mod file into an analysis in TIBCO Spotfire® Analyst.

For information on how to use and share visualizations mods, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_what_is_a_visualization_mod_.htm).

## Running the project in TIBCO Spotfire®

1. From this repository [Releases section](https://github.com/TIBCOSoftware/spotfire-mod-weather/releases), locate and download the source code.
2. [Build the project](https://github.com/TIBCOSoftware/spotfire-mod-weather) in your preferred code editor. [Microsoft Visual Studio Code](https://code.visualstudio.com) is highly recommended.
3. Open an analysis in TIBCO Spotfire® and select Tools > Development > Create visualization mod from the menubar to connect to the project.

For information on how to get started with visualization mod development, [read the TIBCO Spotfire® documentation](https://docs.tibco.com/pub/sfire-analyst/latest/doc/html/en-US/TIB_sfire-analyst_UsersGuide/modvis/modvis_how_to_use_a_visualization_mod.htm).

# Data Requirement

**Every mod handles missing, corrupted and/or inconsistent data in different ways. It is advised to always review how the data is visualized.**

To make this visualization work properly, the underlying data must be formatted in a certain way. It requires City ID, longitude, latitude as specified in the [OpenWeatherMap city data](https://openweathermap.org/find).

# Setup

In this example dataset, we have six columns: city ID, city name, state, country, longitude and latitude.

|id|city|state|country|longitude|latitude|
|-|-|-|-|-|-|
|1261481|New Delhi||IN|77.23|28.61|
|1850147|Tokyo||JP|139.69|35.69|
|2172517|Canberra||AU|149.13|-35.28|
|2643743|London||GB|-0.13|51.51|
|2673730|Stockholm||SE|18.06|59.33|
|4140963|Washington, D.C|DC|US|-77.04|38.90|

Weather mod can be configured to show the current weather conditions for a location with the following settings:
- City ID= id
- Color By = city

The end result will look something like this:

<img src="https://community.tibco.com/servlet/rtaImage?eid=ka54z000000Cuk3&feoid=00N4z000003259m&refid=0EM4z000005MpTm" alt="List Mod for TIBCO Spotfire®" width="60%">

# Configuration

## Getting a API Key

An OpenWeatherMap API Key is required in order to query weather information from the service. [Create a new OpenWeatherMap account](https://home.openweathermap.org/users/sign_up) and select the appropriate plan as per your requirement. More information can be found on [how to start to work with OpenWeatherMap API](https://openweathermap.org/appid#start).

## Setting the API Key

Once you have obtained the API Key, add it as a document property on Spotfire.

## City ID

For optimized performance, it is recommended to limit data using expression to the required city IDs. This is done from the visualization properties, in the Data section.

## Color By

This visualization automatically picks up the color values set in the Cole By axis. For best results, set the Color mode to Fixes. This is done from the visualization properties, in the Colors section.

# Usage

## Toggling temperature units

Temperature values can be switched from celsius to fahrenheit and vice versa by clicking on the °C or °F icons on the weather mod.