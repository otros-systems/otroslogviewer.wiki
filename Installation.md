## Requirements

Minimum **Java Runtime Environment Version 21** is required to run OtrosLogViewer.

[Download Java 21 Adoptium](https://adoptium.net/de/temurin/releases?version=21&package=jre&arch=any&os=any)

## Download

You can download OtrosLogViewer from GitHub: [Current releases](https://github.com/otros-systems/otroslogviewer/releases/latest/)

## Installation

OtrosLogViewer is not providing installer. You have to uzip package and run olv.[bat|sh].
If you want to run OtrosLogViewer for batch processing you have to run olv-batch.[bat|sh].

## Where OtrosLogViewer stores files

|Type           |directory/file                                 |description|
|---            |---                                            |---|
|filter plugins |$HOME/.otroslogviewer/plugins/filters          |Additional plugins to filter log files|
|logimporters   |$HOME/.otroslogviewer/plugins/logimporters     |Logimporter *.pattern files and additional logimporter plugins|
|markers        |$HOME/.otroslogviewer/pluginsmarkers           |Own Marker rules|
|message plugins|$HOME/.otroslogviewer/message                  |Additional message parser plugins|
|config         |$HOME/.otroslogviewer/config.xml               |Application configuration|
|Bookmarks      |$HOME/.otroslogviewer/vfsFavorites.xml         |The location favorites in the file open dialog|
|connections    |$HOME/.otrosvfsbrowser/auth.xml                |The remote connection information (host, username, password...)

