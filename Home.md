# What is OtrosLogViewer?

OtrosLogViewer is software for analyzing an application's logs and stack traces.
It's a tool for interactive, not unattended, log monitoring.

<img width="1476" height="1161" alt="log file screen" src="https://github.com/user-attachments/assets/955501bd-5e44-4eb1-aecd-97fd876e8343" />

## First steps
* [Installation](Installation)

## Features of OtrosLogViewer
  * Loads logs from **remote** servers using **ftp**, **sftp**, **ssh**, **samba** and others ([supported file systems](http://commons.apache.org/vfs/filesystems.html))
  * **Tails logs** from a local disk and sftp
  * Decompresses **gzipped** logs on the fly
  * [Parses custom log patterns](Log4jPatternLayout)
  * [Enables log events searching](SearchEvents)
  * [Provides log filters and pluginnable log filters](Filters)
  * [Enables logs highlighting. Automatic log highlightings based on string match, regular expression or custom Java code](MarkingEvents)
  * Provides pluginnable log parsers
  * [Enables listening on a socket](OpeningLogs#open-logfiles-from-socket)
  * [Adds notes to a log event](Notes)
  * [Saves and loads log investigation with marks and notes](SavingLoadingLogInvestigation)

