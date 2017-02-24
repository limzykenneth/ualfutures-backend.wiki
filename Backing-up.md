Probably one of the most important aspect on maintaining the site yet also the easiest to overlook, backup. A lot of things can happen that can make having a backup useful, [accidental data deletion](https://techcrunch.com/2017/02/01/gitlab-suffers-major-backup-failure-after-data-deletion-incident/), data corruption, hosting site went down or worst case, hacked.

Backing up a Wordpress site is pretty easy! In the control panel, on the menu list on the left find "Tools" then click on "Export", then click "Download Export File" (recommendeded to keep the `All content` selection selected, for full site backup). An XML file of all of the data of the site will then be downloaded onto your computer, save them somewhere you remember (good place will be Dropbox, Google Drive, etc, so you are less likely to lose them).

The above however, will only backup all textual data on the site and will not make a copy of the images uploaded to the site. To make a copy of those, currently the only way is to login to the site's backend and download them (probably should be done by a developer just in case). I will be looking for an easier way to back this up in the future.

**The following are important and make sure you follow them when backing up:**
- **DO** make multiple copies of the backup and preferably save them on separate machines. You don't want to end up without a backup if the web server and your laptop fail at the same time...
- Backup frequently. Preferably once a week but once a month will do as well. This ties closely with how often you make new posts, if the rate of new posts being created is low, you can afford to backup less often. Just remember: **whatever isn't backed up could potentially be lost in a freak accident**.

## Restoring backup
You can get a developer to help with this but is should be simple enough if you follow these instructions.

1. Activate the "Wordpress Importer" plugin if it is not currently activated.
2. On the left menu list, go to Tools > Import, scroll to the bottom under "Wordpress" click "Run Importer".
3. Choose the backup XML file that was downloaded when you exported the site with the instructions above and upload it.
4. Assign the new posts to an existing user and confirm the changes.
5. All the posts should be restored to wherever they should be!

In the case of a site migration, just hand the developer the latest backup if they could not export the latest data from the site (hosting down etc), they should be able to restore the site fully from the backup and the code from this repository.