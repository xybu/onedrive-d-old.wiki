# Work candidates:

## Installer
* User is not warned if they launch install.sh with the wrong credentials - https://github.com/xybu/onedrive-d/issues/134, https://github.com/xybu/onedrive-d/issues/142
* Centos, Gentoo not currently supported by install.sh - https://github.com/xybu/onedrive-d/issues/170, https://github.com/xybu/onedrive-d/issues/131
  
## Documentation / FAQ
* Users are led to expect that a gui installation mode is available for one-drive-pref, but this hasn't yet been implemented - https://github.com/xybu/onedrive-d/issues/134, https://github.com/xybu/onedrive-d/issues/135
* Upgrades from one version to another could sometimes require pip3 install daemonocle -  https://github.com/xybu/onedrive-d/issues/136
* Users are confused by the output of onedrive-d status; the word "sleeping" seems to be an issue -  https://github.com/xybu/onedrive-d/issues/140
* Users need guidance on how to schedule/automate the startup of onedrive-d - https://github.com/xybu/onedrive-d/issues/146
* How to use the file exclusion needs to be made more visible to users - https://github.com/xybu/onedrive-d/issues/151, https://github.com/xybu/onedrive-d/issues/157, https://github.com/xybu/onedrive-d/issues/165, https://github.com/xybu/onedrive-d/issues/171
* Users are confused when file times are being changed on linux filesystem - https://github.com/xybu/onedrive-d/issues/156
* Currently no graphical sync status is https://github.com/xybu/onedrive-d/issues/162


##Core functionality - enhancements
* Users express a desire for greater flexibility in what gets synced, as well as to specify inclusions, as well as the current option of specifying exclusions to sync - https://github.com/xybu/onedrive-d/issues/143, https://github.com/xybu/onedrive-d/issues/152, https://github.com/xybu/onedrive-d/issues/157, https://github.com/xybu/onedrive-d/issues/165, https://github.com/xybu/onedrive-d/issues/81
* Users express a desire for 365 & OneDrive for Business support - https://github.com/xybu/onedrive-d/issues/148, https://github.com/xybu/onedrive-d/issues/161
* Users express a desire for graphical indication about sync status - https://github.com/xybu/onedrive-d/issues/153, https://github.com/xybu/onedrive-d/issues/162, https://github.com/xybu/onedrive-d/issues/117
* Remove the requirement to align the linux fs time stamp with Onedrive - https://github.com/xybu/onedrive-d/issues/156
    
##Core functionality - bugs
* User reports an issue with a specific path in relation to sync exclusions - https://github.com/xybu/onedrive-d/issues/143
* Uncaught OneDriveAPIException exceptions - https://github.com/xybu/onedrive-d/issues/144
* Partial Downloads not resumed if interrupted - https://github.com/xybu/onedrive-d/issues/154
* All worker threads crashing after large file upload (2.1gb or more) - https://github.com/xybu/onedrive-d/issues/160
* Long paths not handled well (or perhaps at all?) https://github.com/xybu/onedrive-d/issues/163
*   
* ##Core functionality - problems
* Integration / dependency of inotify, as well as absence of installation validation, appears to have issues - https://github.com/xybu/onedrive-d/issues/155,  https://github.com/xybu/onedrive-d/issues/164, https://github.com/xybu/onedrive-d/issues/127

* ##Installer - problems
* User encountered a situation where database became locked - https://github.com/xybu/onedrive-d/issues/149

##Not yet triaged:
* 3rd party docs referencing other (similar) repo name - https://github.com/xybu/onedrive-d/issues/169
* https://github.com/xybu/onedrive-d/issues/168
* https://github.com/xybu/onedrive-d/pull/167
* https://github.com/xybu/onedrive-d/issues/166
* https://github.com/xybu/onedrive-d/issues/126
* https://github.com/xybu/onedrive-d/issues/124
* pending feedback - https://github.com/xybu/onedrive-d/issues/107
* pending feedback - https://github.com/xybu/onedrive-d/issues/73
* https://github.com/xybu/onedrive-d/issues/65
* https://github.com/xybu/onedrive-d/issues/42