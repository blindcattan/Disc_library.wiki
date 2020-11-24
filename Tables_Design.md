Table Design

Relational Diagram
Okay this looks not great, LibreDraw is no substitute for visio. or Access. OR MSPAINT

![Rel_Diagram](https://www.dropbox.com/s/kfnqmu45b41txa1/Rel_DIagram.png?dl=0)


## Disks 
* Active_Disk
* Disk_ID PK
* Asset_ref
* Description
* Checksum
* Location_ID
* Group_ID
* Part_Number
* Version_Number
* FIeld 1
* Field 2

## Persons
* Active
* Person_ID
* Person_Name

## ABorrows
* Engineer_ID
* Date_Taken
* Date_Returned

## Groups
* Group_ID
* MasterGroup Group_ID
* hasSubGroup Boolean

## Locations
* Location_ID
* Master_Location
* has_subLocations

