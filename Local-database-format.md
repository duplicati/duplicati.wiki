# Documentation for the local database format

There are two databases used in Duplicati. One is for storing backup job definitions and schedules, and is used to store elements created with the UI. The other database is the _local database_, which is used to keep track of what files and file chunks are stored on the remote destination. There is one local database for each backup job, and the database is required for both commandline and GUI based backup tasks.

## Local database

The layout of the database and the relations in the database has been documented by [@mnaiman](https://github.com/mnaiman):

[![Database relations and layout](https://cloud.githubusercontent.com/assets/2264442/17464239/ace31662-5cda-11e6-8f90-2bb5f3e36610.png)](https://cloud.githubusercontent.com/assets/2264442/17464239/ace31662-5cda-11e6-8f90-2bb5f3e36610.png)