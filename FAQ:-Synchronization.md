## <a name="q1"></a> Synchronization stopped working, how can I find out why?
Please activate debug logging from Settings -> Advanced -> Debug -> Write debugging information into system log.
Then the app creates a file called SyncAdapter-latest.log on the device' external storage under Android/data/org.totschnig.myexpenses/files/logs.
This file should contain some useful information what happens while the app talks with the sync backend. You can send it to support@myexpenses.mobi and we will help you make sense of it.

## <a name="q2"></a> Synchronization does not work on my Xiaomi (MIUI) device. Why?
According to reports by users, on some MIUI devices, synchronization does not work without an "Autostart" permission. See https://github.com/mtotschnig/MyExpenses/issues/450#issuecomment-422437282 for a guide on how to grant it.