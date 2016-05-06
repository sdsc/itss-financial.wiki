# Introduction
This site is supposed to be an all-encompassing administrative dashboard, with cool data visualizations and trends of the past months' finances. However, at time of writing, this tool only has extensive functionality for the bounce tickets.

## Bounce Tickets Tool
**Bounce tickets** are tickets that have been billed, but have been rejected for some reason (listed under invalid reason). The most recent method of resolving bounce tickets was to look at the monthly email sent out which lists every ticket that bounced and the reasoning in a .txt file. Then, someone has to manually fix all of these tickets, which could take a while since there are usually 500+ tickets.

This tool solves most of these problems by providing functionality that includes the ability to:
* View tickets with their corresponding master tickets
* Edit tickets and update it on Footprints
* Filter tickets by cost, reason, or newly added
* Close master tickets

There is much work to be done, but this tool has helped save a lot of time with resolving bounce tickets. There are usually two runs to check for bouncing tickets: the dry run, and the final run. The dry run is usually done before the final run, and gives the opportunity to resolve bounce tickets before they are billed for the month.


### Pages

**/pages/bounce-reports.php** - This is the main page. It makes calls to the business.sdsc.edu database (please contact Henry Jaime to request access) and accesses the _recharge\_pro.invalid\_charges_ table. This is the database of all the bounce tickets and their information. It has the same fields as the bounce ticket report sent to your email. It also accesses the _footprints.master3_ and _footprints.master3\_abdata_ tables in order to update information directly to Footprints. I recommend taking the time to look around and familiarize yourself with the different fields.

**/pages/updateForm.php** - This page allows you to upload bounce reports sent to your email. This is so the tool can detect which tickets have been added since the last round.

**/js/bounce.js** - Contains all of the javascript needed for this page. For every change you make on the page, it stores the ticket number and the field you changed in a JSON, which then gets sent over to editSoap.php to update in Footprints.

**/editSoap.php** - All the magic happens in this file right here. This handles the SOAP calls to Footprints that updates them in the database. Refer to the documentation [here](https://footprints.berkeley.edu/help/FootPrintsHelp/FP80RefMan_Left.htm#CSHID=configuration_of_address_book_in_footprints_for_salesnet.htm|StartTopic=content%2Fconfiguration_of_address_book_in_footprints_for_salesnet.htm|SkinName=helpwindow) to learn more about SOAP calls.

### Database
Here are the different fields you need access to per table, with some explanation on the more important fields.  

**recharge\_pro.invalid\_charges**:
* PROJECT_NUM - The number of the project. Most bounced tickets come from project #3, the Recurring Charges. Currently, the bounce ticket tool only handles bounced tickets from project #3, but there are bounced tickets from projects #1 (SDSC Support) and #18 (IT Monthly Desktop Support - NEW).
* JOB_NUM - The ticket number. Very important for looking that ticket up in Footprints and getting access to more table fields.
* INVALID_REASON - The reason this ticket was bounced. There are usually multiple reasons why a ticket has bounced, so tickets can appear multiple times in the database with the same information, but with different invalid reasons.
* PID
* CLOSE_DATE
* PROD_CODE
* RATE
* RAW_QTY
* QTY
* INDX
* INDX_CHARGE_PCT
* COST
* BUYER
* SELLER

**footprints.master3**:
_Note: The \__B symbols indicate spaces, and that's just the way it's stored in the Footprints database. When you're trying to access this field, you can't use spaces and must use \__B.


* MRID - The ticket number.
* MRREF_TO_MR - A string that lists the parents and children of this string. Parent tickets will look like P(ticketnumber); that is, the ticket number will be prefixed with a P.
* MRSTATUS - Status of the ticket. Can be **Open** or **Closed**
* CLOSE__BDATE - Must be in the format **YYYY-MM-DD**
* BILLABLE - Can be **Yes** or **No**
* INDEX__B**x** - The x represents an integer from 1-6, because tickets can be separated into multiple products/jobs. Index x corresponds with Index Pct x, Seller x, Category x, Rate x, Cost x, etc...
* PERCENT__B**x** - The x represents an integer from 1-6, because tickets can be separated into multiple products/jobs. Index x corresponds with Index Pct x, Seller x, Category x, Rate x, Cost x, etc...
* ITEM__B**x**__BSELLER - The x represents an integer from 1-6, because tickets can be separated into multiple products/jobs. Index x corresponds with Index Pct x, Seller x, Category x, Rate x, Cost x, etc...
* INDEX__B**x**__BRATE - The x represents an integer from 1-6, because tickets can be separated into multiple products/jobs. Index x corresponds with Index Pct x, Seller x, Category x, Rate x, Cost x, etc...
* INDEX__B**x**__BQUANTITY - The x represents an integer from 1-6, because tickets can be separated into multiple products/jobs. Index x corresponds with Index Pct x, Seller x, Category x, Rate x, Cost x, etc...


**footprints.master3\_abdata**
* MRID - Ticket number
* FIRST__BNAME - First name of buyer
* LAST__BNAME - Last name of buyer


### How bounce-reports.php works

1. User sees the bounce-reports.php
* On the server side, bounce-reports.php first reads if there are any filters applied to the search. If there are filters such as new tickets only or certain reasons, then we make note of this before connecting to the database. After we connect to the business.sdsc.edu database, we go into the recharge\_pro.invalid\_charges table and select all of the filtered tickets and corresponding fields. Please be sure that the PROJECT_NUM=3, because we are only looking in the recurring charges. After our database statement is done executing, we put every ticket and its corresponding data in the $ticketData array.
* Using a for each loop, we loop through all of the ticket #s and look them up in the footprints.master3 table. We look at the MRREF_TO_MR column, then see if it has a parent. If so, we add the parent to the $masterData array as a key, and add the ticket as a value. Continue until we have identified all tickets and their parents.
* Then, we lookup the master ticket numbers in the same recharge\_pro.invalid\_charges table to get the same information as we did for the children.
* Start printing out all the information with input boxes for things that can be edited.
* Every time the onchange event is triggered, we take note of the ticket number and the field that was changed, and we put it in a JSON. The JSON ends up looking something like this: {"47436":{"status":"Open","Billable":"No", ...},"47439":{"status":"Open", ...}} That is, the ticket number will be the key, and another JSON object will be the value of that key with field:value pairs.
* Pressing Apply Changes will send this data object to editSoap.php, where the fields will be sorted into a regular field (belonging to the footprints.master3 table) or an absolute field (belonging to the footprints.master3\_abdata table). The field names will be converted into their appropriate names in the Footprints data (for example, closeDate becomes CLOSE__BDATE).
* The SOAP call is made and the fields are changed in Footprints. If you look in the history, it will say changed by Kimberly Ly (via WebServices). If you would like it to say a different name, you would need to provide it different credentials when logging in. You must have a System Administrator account in order to make any changes via Footprints. Currently, the credentials are in a config.php file.
* If nothing went wrong, then a pop up will say, "Issue successfully changed." The JSON storing all the data is cleared, and the user is free to make additional changes.


### How updateForm.php works
1. User goes to updateForm.php
* There are two types of forms: Compare Two Forms and Compare With Latest. 
* Comparing two forms requires two different reports, an old report and a new report. When you upload these two reports, it gets saved on the server as old.txt and new.txt. It strips out all of the information except for the ticket numbers. We save the ticket numbers in an old array and a new array, and using the new array, we check if those tickets are in the old array. If not, then we add that ticket to the changes array, and later save it to the changes.txt file. bounce-reports.php will mark tickets it sees in the changes.txt file.
* Compare with latest works in a similar way, except that it only takes one report. Whatever was named new.txt will become old.txt, and the newly uploaded file will be new.txt. This does not work if there are no files on the server, so the user must upload two forms instead. Be careful about uploading the same file as last time, or else the tool will detect no changes between them and not mark the new tickets.