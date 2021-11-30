# General

Syncthing is a great Open Source solution to sync files across multiple devices.
This wiki article should not address Syncthing in general. You should get an understanding of the basics on your own before you try to understand this example. Syncthing has a quite good documentation.
Start reading here ;-) https://docs.syncthing.net/intro/getting-started.html

Depending on what you would like to achieve you have different possibilities.
So some facts you might have in mind:
* available space on the phone or on the external SD card
* revisions you would like to keep (on the phone and on the remote device)
* simplicity (you just want to get the OABX backups away from the phone )
* if you would like to keep an amount of revisions on the remote site or just a copy of backups on the phone for some time just (in case your phone is broken or get lost for whatever reason)

This example was created on the following problem/goal:
* the phone has a limited amount of space
* an external SD card is available
* unfortunately the OABX backup to the external SD is not working due to SAF restriction with special SD card formats - here ext4
* due to the last two points the revision count in OABX was set to 1
* still the OABX backups created on the phone should be saved on a different device (in case the phone is broken or get lost for whatever reason)
* on the remote device the revision count can be higher >=2
* all backups should be kept / no time based deleted of older backups (so backups of already deleted )

# Basic setup 
## Phone
### OABX Facts & Settings
* around 250 App Backups 
* system + user apps
* backup folder on internal storage
* apk and all data-types are included in the backups
* Number of backup revisions = 1
### Syncthing - Android
* Local Discovery - enabled
* NAT, Global Discovery, Relaying -  all disabled
* Run on Wi-fi
* Run on specific Wi-fi networks (the Home-WLAN)
* configure the OABX backup-folder:
  * ![](images/ip_13.jpg)
  * Folder Type: Send Only
  * Versioning: None

## remote device
_here in this case it is a laptop - running Debian (Bullseye)_
### Syncthing - Debian
* Local Discovery - enabled
* NAT, Global Discovery, Relaying -  all disabled
* Run on Wi-fi
* Run on specific Wi-fi networks (the Home-WLAN)
* configure the OABX backup-folder
  * General:
    ![](images/Folder_Settings_1_General.png)
  * Folder-Type: Receive Only
    ![](images/Folder_Settings_3_Advanced.png)
  * Versioning: No File Versioning
    ![](images/Folder_Settings_2_Versioning.png)



