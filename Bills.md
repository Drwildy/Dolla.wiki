Bills are unlike envelopes or piggy banks in that they have a monthly due date and have a paid/unpaid state.  It is important that our app can keep track of each month's payment in a way that helps the user, not that the user has to work around.  The user needs to be able to look at the details and see exactly when they need to pay they next bill by, the status of whether it has already been paid for this (and past) months, and when those payments were made.  Here is an example of what the website should look like when you click to view a bill's details:

![](https://user-images.githubusercontent.com/7231732/66444018-22248480-ea07-11e9-90dc-02379e85bf25.png)

**Things to Note:**
* Each row in the list stands for a different month.  The app does not just assume that if you haven't paid the most recent month that the next month's payment isn't due.  When the time comes, it will add another row to track the next month's bill too.  
* When a bill is paid, the row is changed from being labeled "unpaid" to "paid - DATE" where DATE is the date that the bill is marked as paid.  This is so users can track when money leaves their account and goes to the bill's owner, NOT when the bill is due.
* The icon/square is red when there is a row that is unpaid at the top of the list, and green when the first row is paid.  Please note we are doing this based off the most recent month.  If someone decides to not mark a previous month as paid and leaves it as unpaid, I do not want to annoy users and force them to go back several months and fix it.
* When you click a row, it will pop a modal.  If the row is unpaid, it will ask if the user wants to mark that month's bill as paid.  If the row is paid, it will ask them if they want to mark it as unpaid again


Based on the above requirements, the BillsController will have to have some logic in it to decide what rows to return to the front end.  The BillsController should return the next month's row when *the next month's due date is within 21 days*

Examples:
* Today is 10/08, Bill is due on the 20th, and the October bill is marked as paid.
The controller should not return November's row because the due date is more than a 21 days away.
* Today is 09/25, Bill is due on the 20th, and September's bill is marked as unpaid.
The controller should not return October's row because the due date is less than 21 days away.  Give the customer time to worry about September's bill before adding more info
* Today is 10/01, Bill is due on the 20th, and September's bill is marked as unpaid.
The controller should return both September's row and October's since we are with 21 days of the next due date.


Bills should be paid with a transaction, and a transaction should be able to be associated with a bill's specific month.  Because of this, I think we will need a separate table to map this relationship where each row has a FK->Transaction, FK->Bill, and Month.  This way we can know what month each transaction was paying for.