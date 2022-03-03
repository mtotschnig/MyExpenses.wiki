## How to set up synchronization?
The following video shows how to create a synchronization back-end on Google Drive, sync existing data from one device, and restore it from another: https://mastodon.social/web/@myexpenses/107893807413260921

## Synchronization stopped working, how can I find out why?
Please activate debug logging from Settings -> Advanced -> Debug -> Write debugging information into system log.
Then the app creates a file called SyncAdapter-latest.log on the device' external storage under Android/data/org.totschnig.myexpenses/files/logs.
This file should contain some useful information what happens while the app talks with the sync backend. You can send it to support@myexpenses.mobi and we will help you make sense of it.

## Synchronization does not work on my Xiaomi (MIUI) device. Why?
According to reports by users, on some MIUI devices, synchronization does not work without an "Autostart" permission. See https://github.com/mtotschnig/MyExpenses/issues/450#issuecomment-422437282 for a guide on how to grant it.