# Introduction

If you use the sftp protocol you can add your openssh public key to a remote ssh server and use your private key to authenticate.

## Simple private key
If you select a ssh key in the open dialog of a sftp location the password field is used for the private key. 

![Selecting remote SSH server with private key](screenshots/1.4.16/selecting-remote.png)

## Pageant
On Windows system you can use pageant to store and unlock private keys. 
If pageant is started with private keys they will be loaded automatically   
