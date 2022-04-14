OtrosLogViewer can read log files from local disks, remote file systems ([supported file systems](http://commons.apache.org/vfs/filesystems.html)) and over a network socket. 

## Open one logfile
If you start otros you can open a log file on welcome screen or by File menu.
![Open menu on welcome screen](screenshots/1.4.16/open-menu-on-welcome.png)

With the file chooser you can browse to your log files, have a look on the preview, filter files and store favorites.
![](screenshots/1.4.16/open-logfile.png)
If the file is parsable for otros your see the info "Can parse <logfilename>".


## Merge more than one logfile together

With the "Merge log files" menu you can choose more than one log file to open. 
The logfiles will be sorted by time and will be displayed together.

![Empty merge files dialog](screenshots/1.4.16/open-files-to-merge.png)

If you selected the files, you can change parser or filter configuration for every file.

![merge log files](screenshots/1.4.16/merge-files.png)

## Open remote files

To open files for example one a remote server with ssh/sftp you must type the protocol into the location text field.
![merge log files](screenshots/1.4.16/selecting-remote.png)

|Protocol   |Example url            |
|---        |---                    |
|ssh/sftp   | sftp://server.com     |
|FTP        |                       |
|Samba      |                       |
|HTTP/HTTPS |                       |


