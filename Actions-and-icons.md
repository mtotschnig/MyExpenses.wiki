## Floating action button

* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_add_white.png?raw=true) **+** Add new object

## Common menu and context actions

* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_save.png?raw=true) **Save**
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_edit.png?raw=true) **Edit**
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_delete.png?raw=true) **Delete***
 ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_add.png?raw=true) **Add new object**

## Transaction list

### Menu

* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_search.png?raw=true) **Search** Allows to filter the list by category, amount, comment, payee/payer, date
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_set_as.png?raw=true) **Templates and plans** Opens the list of templates and plans (recurring transactions)
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_today.png?raw=true) **Distribution** Shows the distribution per category for different periods (days, weeks, months, years) or total. Uses side by side a list view and a pie chart.
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_revert.png?raw=true) **Export and reset** Allows to export to QIF or CSV and optionally delete the exported the data
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_action_balance.png?raw=true) **Balance** Reconcile with bank statement (http://code.gnucash.org/docs/C/gnucash-guide/txns-reconcile1.html)
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_sort_by_size.png?raw=true) **Grouping** Allows to group the list by day, week, month, year
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/print_icon.png?raw=true) **Print** Exports the current visible list to a PDF file

### Contextual menu

* [Layer-list](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable/create_template_from_transaction_icon.xml) of ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_set_as.png?raw=true) and ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_add.png?raw=true) **Save as template** Derive a template from the selected transaction
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_menu_copy.png?raw=true) **Clone** Open form for new transaction with date filled in from selected transaction
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi-v11/ic_menu_split.png?raw=true) **Transform to split** Transform the selected transaction into a split transaction
* [Layer-list](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable/ic_menu_undelete.xml) of ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_delete.png?raw=true) and ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_close_clear_cancel.png?raw=true) **Undelete** The selected transaction that has previously been deleted (voided) undeleted, i.e. the void status removed.

## Template and Plans

### Contextual menu

* [Layer-list](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable/create_instance_save_icon.xml) of ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_menu_copy.png?raw=true) and ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_save.png?raw=true) **Apply and save** The instance is immediately saved without opening an editor
* [Layer-list](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable/create_instance_edit_icon.xml) of ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_menu_copy.png?raw=true) and ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_edit.png?raw=true) **Apply and edit** An editor is opened for the new instance, where the user can change it before saving
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_close_clear_cancel.png?raw=true) **Cancel** Marks an instance of a plan as canceled, i.e. no transaction will be created on the given date
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_revert.png?raw=true) **Reset** Deletes a transaction, if one exists for the given plan instance, or removes the canceled flag, if set

### Plan instance status icons

* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_stat_applied.png?raw=true) **Applied** A transaction has been created for the plan instance
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_stat_cancelled.png?raw=true) **Cancelled** The instance has been flagged as cancelled
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_stat_open.png?raw=true) **Open** No transaction has been created for the plan instance

## Categories

### Menu

* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_upload.png?raw=true) **Setup default categories** Populates the category list with a default set defined by the app
*  180% rotate of ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_upload.png?raw=true) **Export to QIF** Exports the categories to a file in QIF format

### Contextual menu

* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_menu_forward.png?raw=true) **Move** Move to a different main category or transform subcategory into main category
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_add.png?raw=true) **New sub category** Creates sub category under selected main category
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_menu_goto.png?raw=true) **Select this category** or **Select checked categories** Select category or categories for mapping or search filter

## CSV Import

* (No icon) **Parse** Reads the selected file and displays the data 
* (No icon) **Import** Imports the data into database

## Distribution

* (Toggle button) Switch between display of income and expenses
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_menu_back.png?raw=true) **Back** Move back to previous group (day, week, month, year)
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_menu_forward.png?raw=true) **Forward** Move forward to next group (day, week, month, year)
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_sort_by_size.png?raw=true) **Grouping** Switch to a different grouping (by day, week, month, year, or none)
* (checkable) **Show pie chart** Toggle display of pie chart
* (checkable) **Aggregate expenses and income** If checked, expenses and income are aggregated in one list and pie chart and toggle button is hidden

## Folder selection screen

* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_add.png?raw=true) **New folder** Create new folder
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_menu_goto.png?raw=true) **Select this folder**
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_action_up.png?raw=true) **Up** Navigate one level up

## Expense Edit

* [Layer-list](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable/save_and_new_icon.xml) of ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_save.png?raw=true) and ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_add.png?raw=true) **Save and new** Save the transaction and leave the editor open for a new instance
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_menu_refresh.png?raw=true) **Invert** For transfers invert direction (swap from and to accounts)

## Account Edit
* (No icon) **Set sort key** Define sort position
* (checkable) **Exclude from totals** If checked, account is not included in aggregated totals displayed in navigation drawer

## Home screen shortcuts

* [Layer-list](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable/shortcut_create_split_icon.xml) of (dark background) and ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi-v11/ic_menu_split.png?raw=true) **New split transaction**
* [Layer-list](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable/shortcut_create_transaction_icon.xml) of (dark background) and ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_add.png?raw=true) **New transaction**
* [Layer-list](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable/shortcut_create_transfer_icon.xml) of (dark background) and ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi-v11/ic_menu_forward.png?raw=true) **New transfer**


## Button icons

* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_action_browse_dark.png?raw=true) (dark) and  ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_action_browse_light.png?raw=true) (light) **Browse for folder** Opens folder selection screen
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_action_calc_dark.png?raw=true) (dark) and  ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_action_calc_light.png?raw=true) (light) **Calculator** Opens calculator

## Notification icon

* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_home_dark.png?raw=true) Used for error notification from auto backup
* ![](https://github.com/mtotschnig/MyExpenses/blob/master/myExpenses/src/main/res/drawable-mdpi/ic_home_dark.png?raw=true) Used for feedback from automatic insertion of plan instances
