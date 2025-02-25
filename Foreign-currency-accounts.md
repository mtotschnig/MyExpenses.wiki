Version 3.9.6 introduces a new handling of foreign currency accounts. These are the main changes:

### Dynamic exchange rate

By default, the exchange rate set for the account is considered static and is used for calculating the equivalent amount of all transactions and the current value of the account. But if you configure the account to use dynamic exchange rates, you will be able to set a specific rate and equivalent amount for every transaction. For calculating the current value, the latest stored exchange rate will then be used.

![account_dynamic](https://github.com/user-attachments/assets/86cec6e6-2cd7-407d-b35b-d5d54d299669)

### Show equivalent value

The account list can be configured to show the equivalent value of foreign currency accounts. This allows to better understand how the numbers in the aggregate currency and Grand Total accounts are calculated.

![show_equivalent_value](https://github.com/user-attachments/assets/82f344c2-653c-48f7-a000-f9a1e2c02fa6)

### Automatic daily exchange rate download

The latest stored exchange rate might become outdated, if you are not entering transactions in a given foreign currency every day. By enabling automatic daily exchange rate download, you can make sure that the current value of your foreign currency accounts is calculated with the freshest exchange rate. Every currency can be activated separately, and also be configured with a specific provider.

![automatic_download](https://github.com/user-attachments/assets/16539a25-712f-460e-8356-30c0fa07daad)

### Historic prices

For every foreign currency used in an account with dynamic exchange rates, inspect all downloaded rates. If you manually add a rate for a specific day, it will take precedence over the downloaded rate.

![historic_prices](https://github.com/user-attachments/assets/fbcd4825-10ab-4348-bf57-ed5b5408caec)

Thanks to Erzat Jidebaev for sharing his ideas which inspired this new functionality.
