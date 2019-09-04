# Object Definition
## Envelope
An envelope tracks money for a specific purpose for a month.  An envelope has a set budget amount for each month, and will display to the user how much has been spent for a given month/period.  As a transaction occurs and the user spends money, that amount is deducted from the envelope.  

A list of envelopes is displayed on the homepage of the app, and when a user clicks on a budget it will open into a transactions view for that specific envelope.  It shows a stat graph of the user’s spending for that category, a list of transactions the envelope, and either where overflow is going or how much overflow is leftover.

An envelope is visually represented as a rectangle. A user may attach an icon to an envelope.

## Transaction
A transaction is any transfer of money, either between entities inside the app or from/to the app.  There are three kinds of transactions.
* **Transfer** - A transfer is a transaction between two entities, such as moving money between two envelopes or from an envelope to a piggy bank.  Transfers can be split between entities (more below)
* **Deposit** - A deposit is when money is added to an entity in the app.  A deposit might be made when entering in a new paycheck to the system.
* **Withdrawal** - A withdrawal is made when money leaves the app system.  This might be made if the user take money out of a piggy bank or pays with cash/debit.  

The "from" part of a transfer can be split between multiple entities.  For example, a user might go to Walmart and purchase some grocery items as well as some gifts.  

The transaction page shows all transactions for a given amount of time (by default, the current month).  It should also show a graph giving the user stats about usage.

## Payment Method
A payment method is used by the user to track how a user is paying for things.  Under the covers, it is basically an alias for a type of transaction.  There are two types of payment methods: credit cards and debit/cash.  A **credit card** is an alias for a transfer to the "Credit Card" bill.  This way whenever the user has to pay the credit card bill at the end of the month, all the money required for that bill is held underneath the "Credit Card" bill.  A **debit/cash** transaction is just an alias for a withdrawal transaction as when the user makes this type of transaction money is leaving their account.

Whenever a user makes a new transaction, it will default to whatever the default payment method is but they will be given the option to change it.  They can add/edit/remove payment methods from the settings menu.

## Bill
A bill is an entity that holds money for a specific bill.  Bills are a set, re-occurring, monthly amount (with the exception of credit card bills, more on that later).  A bill can have an optional due date.  Throughout the month, users can mark bills as paid.  Bills are visually represented as a square.

A credit card bill is the one exception of a bill without a set monthly total.  As a user pays for things with the credit card, money is transferred from the appropriate envelope to the credit card bill.  In this way, a credit card bill functions very similarly to an envelope.  However, from a UI perspective, a credit card bill is represented as a bill.

## Piggy Bank
A piggy bank is an entity that holds money the user is saving.  Piggy banks are meant to hold money for long periods of time, whether the user is saving for a vacation or maintaining an emergency fund.  Money may be transferred from/to piggy banks, as well as deposits or withdrawals coming straight from the piggy bank.  Money may also be budgeted monthly to go to a piggy bank (i.e., the user wants to save $50 a month toward vacation).  

A piggy bank is visually represented by a circle.  A user may attach an icon with a piggy bank.
