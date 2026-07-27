OtrosLogViewer can read log files from local disks, 
remote file systems ([supported file systems](http://commons.apache.org/vfs/filesystems.html)) and over a socket. 

## Open one logfile
If you start otros you can open a log file on welcome screen or by File menu.
<img alt="Open menu on welcome screen" src="https://github.com/user-attachments/assets/174cbf64-0987-4dbe-8b41-9a5560058246" />

With the file chooser you can browse to your log files, have a look on the preview, filter files and store favorites.
![](screenshots/1.4.16/open-logfile.png)
If the file is parsable for otros your see the info "Can parse <logfilename>".

## Merge more than one logfile together

With the "Merge log files" menu you can choose more than one log file to open. 
The logfiles will be sorted by time and will be displayed together.

![Empty merge files dialog](screenshots/1.4.16/open-files-to-merge.png)

If you selected the files, you can change parser or filter configuration for every file.

![merge log files](screenshots/1.4.16/merge-files.png)

## Open compressed archives
If one log file is compressed in a zip/gzip/tar/bzip2 archive you can open the file with the "open" button or per double click.
If you have compressed more than one log files or mixed with other files you can explore the archive 
by putting the type at the beginning of the location text field.
![img.png](screenshots/1.4.16/open-zip-file.png)

|File type  |Example url                                |
|---        |---                                        |
|zip        |zip:file:///C:/moreThanONeLogFile.zip!/    |
|tar        |tar:file:///C:/moreThanONeLogFile.tar!/    |
|bzip2      |bzip2:file:///C:/moreThanONeLogFile.bz2!/  |
|gzip       |gzip:file:///C:/moreThanONeLogFile.gz!/    |
See [supported file systems](http://commons.apache.org/vfs/filesystems.html)

## Open remote files

To open files for example one a remote server with ssh/sftp you must type the protocol into the location text field.
![merge log files](screenshots/1.4.16/selecting-remote.png)

Example of more supported protocols.
|Protocol   |Example url            |
|---        |---                    |
|ssh/sftp   | sftp://server.com     |
|FTP        | ftp://server.com      |
|Samba      | smb://server.com      |
|HTTP/HTTPS | https://server.com    |
See [supported file systems](http://commons.apache.org/vfs/filesystems.html)

Also supported is to open files from http/https urls per drag and drop.

### Simple private key
If you select a ssh key in the open dialog of a sftp location the password field is used for the private key.

![Selecting remote SSH server with private key](screenshots/1.4.16/selecting-remote.png)

### Pageant
On Windows system you can use pageant to store and unlock private keys.
If pageant is started with private keys they will be loaded automatically

<a name="open-logfiles-from-socket"/>

## Open logfiles from socket
OtrosLogViewer is able to receive log events on socket. Port and log format can be choosen. Many sockets with different log format can be opened, all events will be imported into one view.

To enable logs listening, you need to:

1. Configure you application to send log events on socket ([java.util.logging.SocketHandler](http://java.sun.com/j2se/1.4.2/docs/api/java/util/logging/SocketHandler.html) or [SocketHandler](http://docs.oracle.com/javase/1.4.2/docs/api/java/util/logging/SocketHandler.html)). Log events have to be formatted as plain text (not seriaized java objects)
1. Select the **Start socket listener** option in the Tools menu in OtrosLogViewer ,
1. Choose log format and port number,
1. Start your application with the predefined log configuration.

![Open socket dialog](screenshots/1.4.16/open-socket.png)