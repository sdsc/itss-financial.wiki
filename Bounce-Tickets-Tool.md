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


### How does this thing work?

**/editSoap.php** - All the magic happens in this file right here. This handles the SOAP calls to Footprints that updates them in the database. Refer to the documentation [here](https://footprints.berkeley.edu/help/FootPrintsHelp/FP80RefMan_Left.htm#CSHID=configuration_of_address_book_in_footprints_for_salesnet.htm|StartTopic=content%2Fconfiguration_of_address_book_in_footprints_for_salesnet.htm|SkinName=helpwindow) to learn more about SOAP calls.

**/pages/bounce-reports.php** - This is the main page. It makes calls to the business.sdsc.edu database (please contact Henry Jaime to request access) and accesses the _recharge\_pro.invalid\_charges_ table. This is the database of all the bounce tickets and their information. It has the same fields as the bounce ticket report sent to your email. It also accesses the _footprints.master3_ and _footprints.master3\_abdata_ tables in order to update information directly to Footprints. I recommend taking the time to look around and familiarize yourself with the different fields.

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
* MRSTATUS - Status of the ticket. Can be open or closed
* CLOSE__BDATE - 