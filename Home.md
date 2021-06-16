# Challenge description.

Imagine you are working at a financial company, this company already has a group of services to transfer money between two users of the system using an account number.
Your company wants to provide an API to see the list of transfers made in the last month. A final User can have more than one account.

## Requirements

● You need to persist the information of each transfer (sender account, recipient account, amount, description, date of the transfer, currency)

● A user can have more than one account.

● You need to have a REST API to populate the transfer table. This API must have a security layer to avoid unauthorized access.

● You need to allow a user API to see the movements from the previous month. Each movement needs to show if the user sent or received the money, the amount (expressed in USD) of the transfer, the date, the name of the user who sent or received the money, depending on the case and the account used to send or receive the money.

● The amount of the transfer must be shown always in USD, if the transfer was made in a different currency, apply the conversion using the next public API

https://api.exchangeratesapi.io/latest?base=USD 

(documentation:https://exchangeratesapi.io/)

● The UI must let the user filter by date or movement type or both

● There must be an API in the backend to return the list of transfers, this result must be paginated and receive the filters from the front end, these fields must be validated. This API must include a security layer to not let users see the transfers of other users.

