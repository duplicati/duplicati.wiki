This is intended to give new users of Duplicati some basic technical background to understand the Duplicati UI options a bit better.

# Duplicati data base
Duplicati keeps track of it's backup process with a local database. Some times this data base can run out of sync with your actuall backup data and you may need these UI options:

1. **Delete local data** (will delete the local DB)
2. **Repair local data base** (fixes and rebuilds the DB by checking the backed up files against your local files)
3. **Verify backup files** (performs some basic consistency checks against some random backup data - not a full verify)


## Background
When Duplicati runs for the first time, it naturally needs to figure out what files you want it to backup.
1. Duplicati looks at the list of files+directories you have defined in the backup settings (Tab "Source Data").
2. Internally it then creates a list of all the files it finds in the directories you defined.
3. This list can be huge and thus a database is created to hold the list of all the files you want to backup.
4. Duplicati then starts with the actual backup process - compresses and encrypts a bunch of files and copies resulting file over to your backup destination. In parallel it keeps track of what files have been processed, their size, change date etc in this database. This is just the high level description. If you care for [the real technical stuff, take a look at this](https://helgeklein.com/blog/2014/02/block-based-encrypted-cloud-backup-duplicati-2-0/). :-)

## Impact
* If the local DB is corrupted/out of sync/invalid/etc, your repeating backup opperations will most likely fail. If this is the case, the error message in the Duplicati logs will most likely tell you to run a repair on the local data base.
* A corrupted local DB does NOT affect your remote backup data. The remote data is still there, it can most likely just not be updated any more. You will need to fix the local issue in order to maintain a current up to date backup.
* Some times, the repair may be unsuccessfull. One option is then to remove/delete the local DB and get it rebuild using the "Repair local data base" option.

##DB FAQ
**1. Can I restore my data when my local DB is corrupt or missing?**

**A:** Yes, you can restore your Duplicati backup data from your remote location even when the Duplicati local DB is missing or corrupt. The DB is mostly needed to keep track of what files are already backed up into the remote location and what changes to your local files will need to be sent to the remote backup location in the next backup run.