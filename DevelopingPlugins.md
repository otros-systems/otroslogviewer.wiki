# Extensions

OtrosLogViewer supports several types of extensions that allow you to customize and extend its functionality:

  * [Log importers](ImplementLogImporter)
  * [Automatic markers](ImplementingAutomaticLogMarker)
  * [Log filters](ImplementingLogFilter)
  * [Message formatters](ImplementingMessageFormatter)
  * [ImplementingMessageColorizer Message colorizer

## Preparing the Development Environment

To develop a plugin for OtrosLogViewer, you need to add the `olv-api` module as a dependency to your project.

The dependency is available from Maven Central:

https://central.sonatype.com/artifact/io.github.svennissel/olv-api

`implementation("io.github.svennissel:olv-api:1.5.1")`
```
<dependency>
    <groupId>io.github.svennissel</groupId>
    <artifactId>olv-api</artifactId>
    <version>1.5.1</version>
</dependency>
```

You can include it in your Maven or Gradle build configuration.

If you are looking for a complete example, including plugin packaging and JAR creation, you can fork the sample Gradle project available at:

https://github.com/svennissel/logviewer-plugins

## Installing Extensions

OtrosLogViewer loads extensions from two plugin directories:

* `$OLV_HOME/plugins` – available to all users on the system
* `$HOME/.otroslogviewer/plugins` – available only to the current user

After implementing your extension, copy the generated JAR file into the appropriate plugin directory. The extension will be discovered and loaded automatically the next time OtrosLogViewer starts.

### Plugin Directory Structure

```text
$OLV_HOME | $HOME/.otroslogviewer
└── plugins/
    ├── filters/       -> Log Filter plugins
    ├── logimporters/  -> Log Importer/Parser plugins or property definitions
    ├── markers/       -> Automatic Marker plugins or property definitions
    └── message/       -> Message Formatter and Message Colorizer plugins or property definitions