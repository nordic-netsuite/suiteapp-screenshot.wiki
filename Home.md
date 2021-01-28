Welcome to the suiteapp-screenshot wiki!
# The Alterview Screenshot Messenger SuiteApp is a tool for connecting with other employees in the organization and ask for help or to simply remind them of any actions that might be needed. Very helpful for organizations with employees spread across geographical locations in different time zones. 
A great way to enhance productivity and communicate quick and easy.

## Overview
Alterview Screenshot Message provides is a tool for communication and collaboration within NetSuite.
Connect with other employees and ask for help or to remind them of any actions that might be needed. Very helpful for organizations with employees spread across geographical locations in different time zones. 
A perfect tool during implementation when the end user wants to ask questions to the team members.   

## Key Benefits
Facilitate cooperation
Enhance Productivity with access to the record for immediate attention 
Attach a Screenshot that can be edited with text and highlighted areas 
Easy to learn and install

## Quick Summary 
A custom portlet with Messages let your organization communicate and help each other’s in NetSuite. Start a new message directly from a record or create a o new message from the Screenshot portlet. 

 
## Features 
Start a message directly from a record and the receiver can access the same page and make any adjustments that might be needed. 
The message includes a Screenshot Image that can be edited with text or highlighting a special area in the page. It also has a link to the original record for easy access and assistance. 
See if outgoing messages have been read.


# SETUP GUIDE
The following sections must be done by a user with Administrator Responsibility.
## Bundle installation
Install bundle 225652 AVNS Screenshot->Alterview from the Repository.

## Prerequisites
All User Roles must have the permission List->Custom Record Entries (View)
The Browser must allow pop-ups
 
## Administrator Setup
The bundle has two inactive search templates that needs to be customized and Saved as the company’s own alerts. 

### Screenshot Message Alert New Message (customsearch_avns_ss_m_alert_on_create)
The search sends an email-alert when a message is created.

* Edit the search and add all employees as recipients under the subtab Specific Recipients and change the name of the search and choose Save as 
* On the email tab, change the Reply to address to a No Reply address in your company <br> FROM: "noreply" <{email_address }>
* The user can unsubscribe to this search by changing the value in personal settings – Set preferences - Alerts

### ScreenShot Message - Weekly notification (customsearch_avns_ss_m_alert_weekly)
The search sends an email-alert weekly to reminder the user if there are any unread messages in the users inbox.

* Edit the search and change the name of the search and choose Save as 
* On the email tab, change the Reply to address to a No Reply address in your company <br> FROM: "noreply" <{email_address }>

