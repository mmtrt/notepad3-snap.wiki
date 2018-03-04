## notepad3 Snap

## Install

`snap install notepad3`

***After installing this snap it is mandatory to run below command without connecting it snap will not work***

`snap connect notepad3:process-control`


## Fixes

**KDE Plasma has issues for wine apps pinned on taskmanager.**

1. Edit file with your fav editor with root access.
 `/etc/xdg/taskmanagerrulesrc`

1. Change
 `ManualOnly=Wine`

1. To
 `#ManualOnly=Wine`

1. Save
 logout then login

**KDE Plasma default font rendering on wine not so good.**

1. Open plasma settings

1. Open fonts 

1. Change use anti-aliasing to `enabled` from `default`

1. Open configure

1. Change Sub-pixel rendering type to `RGB` from `System default`

1. Change Hinting style to `Slight` from `System default`

1. Apply then run the snap app

## Issues


