## Install

`snap install notepad3`

***After installing this snap it is mandatory to run below command without connecting it snap will not work***

`snap connect notepad3:process-control`


## Fixes

KDE Plasma has issues for wine apps pinned on taskmanager.

1. Edit file with your fav editor with root access.
 `/etc/xdg/taskmanagerrulesrc`

1. Change
 `ManualOnly=Wine`

1. To
 `#ManualOnly=Wine`

1. Save
 logout then login

## Issues


