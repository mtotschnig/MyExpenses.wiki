# List of menu and contextual actions by screen

## Common context actions

* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_edit.png?raw=true) **Edit**
* ![](https://github.com/android/platform_frameworks_base/blob/master/core/res/res/drawable-mdpi/ic_menu_delete.png?raw=true) **Delete**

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
