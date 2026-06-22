## How to transfer data to a new device?

1. On the old device, open the app, from the menu select Settings -> Backup / Restore -> Backup.
1. This will create a ZIP archive, that you need to copy to the new device:
   1. The easiest way to transfer the backup is to activate "Share exports and backups", before creating the backup, then you can select between any communication app, that you also use on the new device (Email, Signal, WhatsApp, etc.)
   1. Alternatively, select the "Files" section in the Settings, then select the last backup, and then click on Share.
1. On the new device, open the app. The Restore functionality can be called
    1. either from the onboarding screen (on the third page with title "Let us set up your first account", in the bottom left corner, there is an icon representing a user, that opens a menu with entry "Restore local backup file").
    1. or, after having finished onboarding, from the menu select Settings -> Backup / Restore -> Restore.
1. Select the file, and confirm.

## How do I delete app data? After uninstalling and re-installing the app, data seems automatically restored?

This happens, when you have opted into Google's backup of app data while you configured your device. In order to delete the data that My Expenses holds, you need to open the Application Manager from the System Settings, then select My Expenses, then Storage, then Clear Storage.
If you only want to delete one or a few accounts in My Expenses, you can do so from the account list by long tapping on an account, and select Delete from the popup menu.

## How can I backup my data for the case my device gets lost?

With My Expenses, your data is in your control, thus it is not stored on any servers. This also means that it is your responsibility to create manual backups or configure automatic backups.

On the one hand, if the app is installed from Play Store, you can opt in to Google's feature of backing up app data. My Expenses does cooperate with this feature. But neither the app, nor you have any control on the schedule, and there is no obvious way of checking that the backup works correctly.

On the other hand, My Expenses has its own auto-backup mechanism, which can store the backup files on a cloud storage. First you need to add a synchronization backend (You do not need to select any of your accounts for synchronization). Then on the screen where you activate auto-backup, you select the synchronization backend. [This video](https://mastodon.social/@myexpenses/113769539576702782) illustrates the setup.

## What are the different share options?

If you activate the option "Share exports and backups", you have the following options for setting "Upload URL":
* If it is empty, each time you create an export or backup, the system will prompt you to select an app which will receive the file.
* A mailto link (e.g. "mailto:john@my.example.com) will create a message in your email client with the given recipient, and the file as an attachment.
* An ftp link (e.g. "ftp://login:password@my.example.org:port/my/directory/") will be handled by [SendWithFTP](https://f-droid.org/de/packages/org.totschnig.sendwithftp/) if installed on the device.
* Since version 3.3.9, you can also use an http(s) URL representing a resource which allows PUT requests, for example a WebDAV collection URL. Username and password can also be provided as part of the URL as shown in the ftp URL example. 

## How does database encryption work?
Currently (since version 3.5.0) encryption can only be activated during first run of the app. On the second screen of the Onboarding Wizard, there is a menu labeled "Experimental" with a "Encrypt database" item. If you want to make use of this feature with existing data, you must first create a backup, and reinstall the app. If you activate Encryption on the second screen, and then on the third screen select the backup archive to restore, it will be imported into an encrypted database. 
The passphrase is managed via Android's KeyStore and can not be extracted from the device. Consequently data will not be backed up via Androids backup service. When you create a backup from the app's settings, the database is decrypted. You can encrypt the backup archive by setting a "Passphrase for backups".

## Pros and cons of copying or linking attachments
Starting with version 3.6.5, you can attach multiple documents to transactions (by default images and PDF files, additional MIME types can be configured in the Advanced section of the Settings).

When you copy attachments, they will still be available if the original is deleted, but it will take up more space on the device's storage. Linking attachments has two drawbacks: 

1. If the original is moved or deleted, you end up with a broken link.
2. Android has a limit on the number of permissions that an app can hold on content from other apps. This limit is 512 since Android 11, and only 128 prior to it. So if you make heavy use of this feature, you might have to switch to copying attachments.

## Expense and income categories
As of version 3.6.7, categories can be flagged as expense and/or income categories, which gives four types, dependent on the flags set:

|                 |Expense Flag |Income Flag  |
|-----------------|:-----------:|:-----------:|
|expense category |   &check;   |             |
|income category  |             |   &check;   |
|neutral category |   &check;   |   &check;   |
|transfer category|             |             |

The point of these types is to determine the effect of a transaction on the sums of expenses, income and transfers. The following table illustrates how transactions with positive and negative amounts behave, when they are assigned to these different types:

|      |expense category|income category|neutral category|neutral category (aggregate)|transfer category|
|:----:|:--------------:|:-------------:|:--------------:|:--------------------------:|:---------------:|
|**+** |    -expense    |   +income     |    +income     |      +income/-expense      |     +transfer   |
|**-** |    +expense    |   -income     |    +expense    |      -income/+expense      |     -transfer   |

The idea is to reflect following use cases:

* You receive a refund for a purchase you had registered previously. You assign the refund to an expense category, and it will not increase the sum of income, but decrease the sum of expenses.
* You want a tax payment not be seen as an expense, but as a reduction of your income: You assign it to an income category.
* You transfer money between two accounts, where only one is managed by My Expenses: You assign it to a transfer category.

The aggregate option is set globally on the Distribution screen, or individually for each budget. When it is set, a transaction mapped to a neutral category will affect the calculation of income or expense sums, independent of it being positive or negative. In other words, it behaves like an expense category for the calculation of the expense sum, and like an income category for the calculation of the income sum.

How are transactions that are not mapped to a category, accounted for? In the Settings (Data section) there is an option allowing you to decide if the "Unmapped" category is considered as neutral (as in versions prior to 3.6.7, and by default), or represents transfers.

By default, amounts are shown in red or green based on the category type, which might seem confusing, but helps understand the sums for expenses and income, but this can be configured as explained [here](https://github.com/mtotschnig/MyExpenses/wiki/FAQ:-UI#why-are-some-expenses-shown-in-green-some-income-shown-as-red).

## Split transactions with income and expense parts
Imagine you have the following split transaction:

![grafik](https://github.com/mtotschnig/MyExpenses/assets/1485456/b0a40165-a675-4a08-bf31-14f20f9eed47)

It represents a use case, where you hand-in a 200$ voucher at a shop, buy groceries for 100$. As a result you receive 100$ in cash. In the group header of the transaction list, this is correctly identified as 200$ income, 100$ expenses:

![grafik](https://github.com/mtotschnig/MyExpenses/assets/1485456/eaa0020d-b23d-45bc-bc2e-7fbd6a81f1a3)

Prior to version 3.6.7, the totals in the account list behaved differently, they only took the whole split transaction into account, which resulted in an income of 100$:

![grafik](https://github.com/mtotschnig/MyExpenses/assets/1485456/9544d3fd-6789-42fb-b97c-f8cbdfb13809)

This has been fixed in version 3.6.7. Now both contexts give the same information:

![grafik](https://github.com/mtotschnig/MyExpenses/assets/1485456/44d47d2f-eb54-4b43-b181-9e88b82ab80e)

## Strategies for merging duplicate parties
On the "Parties / Debts" screen, if you merge duplicate parties, you can decide to either delete the duplicates or group them together. 

![grafik](https://github.com/mtotschnig/MyExpenses/assets/1485456/1b662a58-418b-4f7e-a979-60d39b918fa4)

The idea of the second option is motivated by the following use case: Imagine that you import transaction data from an external source (e.g FinTS, CSV, etc.), and various spellings appear in this data for one and the same party, or the same party appears with different bank details. If you deleted these variations during a merge, they would be recreated each time, you import data from the same source. Grouping duplicates together allows you to keep all variants and bank details linked to one main entry.

## How to configure the source for picture attachments?

By default, on Android 11 and higher, when you attach a picture to a transaction, the pre-installed system camera app will be used. This is due to  [OS restrictions](https://commonsware.com/blog/2020/08/16/action-image-capture-android-r.html). Under Settings -> Advanced -> Take picture, there are 2 options to configure this behavior:

1. If you switch on "Select source", you will be able to pick a picture from the Gallery in addition to taking a picture with the camera.
2. "Camera app" allows you to configure an alternative camera app. Since the OS does not allow the app to query which camera apps are available, you need to provide the package name, e.g. "net.sourceforge.opencamera" for OpenCamera.

## How to make an inactive account visible again?
V1: From the Navigation Drawer, open Manage Accounts, then Flags. 
V2: Open the Data menu ({} icon top right), then Flags.
Then you can either click on the Visibility icon for the Inactive flag, or open the More options menu for the flag (three vertical dots) and then click on Select. Then you deselect the accounts, that you want to make active again.