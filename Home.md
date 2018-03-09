## notepad3 Snap

## Install

_Note: After installing this snap it is mandatory to connect plugs without connecting these snap will not work_

**Stable Edge**

`sudo snap install notepad3 --edge`

**Mandatory Plug**

`sudo snap connect notepad3:process-control`

**Optional Plugs**

`sudo snap connect notepad3:hardware-observe`

`sudo snap connect notepad3:removable-media`

`sudo snap connect notepad3:cups-control`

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


