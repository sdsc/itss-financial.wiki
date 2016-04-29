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
**/pages/bounce-reports.php** - This is the main page. It makes calls to the business.sdsc.edu database (please contact Henry Jaime to request access) and accesses the **RECHARGE_PRO.INVALID_CHARGES** table. This is how you get access to all of the bounced tickets. To get access to fields only accessible in Footprints, go to the **FOOTPRINTS.MASTER3** and **FOOTPRINTS.MASTER3_ABDATA** tables. I recommend taking the time to look around and familiarize yourself with the different fields. I shall explain the fields needed later.