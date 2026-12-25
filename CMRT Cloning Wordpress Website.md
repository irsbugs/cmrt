# Cloning WordPress Website

## Introduction

On the VentraIP hosting system the CMRT WordPress website is at the top domain of: *cmrailtrail.org.au*.

The creating of sub-domains is supported. E.g. The CiviCRM standalone application is in the sub-domain: *crm.cmrailtrail.org.au*

The VentraIP CPanel has a *WordPress Management* section, which provides the facility of making a *clone* the of the main website into a sub-domain. 
a
The VentraIP `CPanel -> Tools -> Domains -> WordPress Management` displays the WordPress Toolkit. For the Castlemaine Maryborough Rail Trail there is the *Clone* button. You can set the name of the sub-domain for the cloned website. Commonly used names are *staging.cmrailtrail.org.au* and *dev.cmrailtrail.org.au*.

Prior to cloning it is recommended that a backup of the WordPress website files and database be performed. This is performed using the *Backup/Restore* facility.

Once a cloned website has been created, then all development, changes and testing are performed on the clone. With the cloned website performing OK after being change the WordPress management facility called *Data Copy* to move the staging websites data and database to the production website. 

## WordPress Management

This is provided by VentraIP as part of CPanel. Login directly to CPanel of select it from the VIP login...
![CPanel select](images/clone/c01.png)

In CPanel click on *WordPress Management* in the left hand panel...
![WordPress Management select](/images/clone/c02.png)

Data Copy creates a restore point.




Upon clicking *Clone* then the *Clone Castlemaine Maryborough Rail Trail* screen is displayed.

```
Location
Source: cmrailtrail.org.au  at Show Path: /home/cmrailtr/public_html
Target: Create subdomain (checked)
staging.cmrailtrail.org.au/   <-- Leave the path blank to clone in the root directory.

Use existing domain: (unchecked)

Database
Name: cmrailtr_wp_63c18 (random generated characters)
```
...then click *Start*
