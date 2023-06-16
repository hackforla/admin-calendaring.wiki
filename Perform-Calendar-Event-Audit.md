# Perform Calendar Event Audit

Copy the following block of instructions into a new comment on your issue and select the green `Comment` button to create the comment. Follow the instructions in the comment you just created.

```
## Perform Calendar Event Audit
### Purpose
In this step, you will be adding meetings from the team's calendar to the audit spreadsheet so that the details can be used to audit the Zoom Setup spreadsheet, Zoom accounts and hackforla.org meeting data.
### Task Outline
You will open the team's calendar and resource 1.0 and add all the meeting data from the team's calendar to the `Team Calendar Events` sheet.
### Task Details
- [ ] Close the wiki page you just opened
- [ ] Open Resources
   - if you are the PM on the project, open the project's email account and go to the calendar
   - if you are the doing this work via the hfla-email-all, open the [calendar](https://calendar.google.com/calendar/) for hfla-email-all
     - access the project's calendar by finding the email/name in the left panel, under `My calendars`, and checking the box(es) (make sure no other boxes are checked)
   - open resource 1.0 in a new window
   - set up side by side view with issue window, team's calendar and resource 1.0

_You will now add meeting details._
- [ ] Add meeting details to the `Team Calendar Events` sheet
  - move to the next month on the team calendar
  - repeat for every unique meeting on the calendar (e.g. if a meeting repeats weekly, add it's details only once)
     - select the meeting you want to add details about, then select the pencil icon to access the details about the meeting
     - on the `Team Calendar Events` sheet, fill out columns A through O with the details about the meeting (columns L and M will auto fill if `YES` is selected for column K)
    - to fill out column G `Zoom Account`, use the following tips: 
       - if the Zoom account is not mentioned in the description of the meeting, select `Unknown`
       - if you know that it is a team member's personal account, select `Personal`
       - if the link starts with: `https://us02web.zoom.us/j/445145****?`, select `Bonnie's Zoom`
   - once all the information for the meeting has been added, select the `X` next to the meeting name  on the team's calendar to exit the details window
- [ ] Close out this task
_You are done with all the steps in this task. Close it out in the main body of the issue_
   - check the box for `Perform Calendar Event Audit` in the `Audit` action items of this issue
   - remove `status: needs calendar event audit` label
   - close the tabs you just opened (spreadsheet, calendar)
   - hide this comment as RESOLVED, you are finished with this step
```
```
TO DELETE
## Perform Calendar Event Audit
- [ ] Open Resources
   - if you are the PM on the project, open the project's email account and go to the calendar
   - if you are the doing this work via the hfla-email-all, open the [calendar](https://calendar.google.com/calendar/) for hfla-email-all
     - access the project's calendar by finding the email/name in the left panel, under `My calendars`, and checking the box(es) (make sure no other boxes are checked)
   - open resource 1.0 in a new window
   - set up side by side view with issue window, team's calendar and resource 1.0
### Compare meetings in the Zoom Setup spreadsheet against the team's calendar
_In this step, you will determine if the meetings in the Zoom Setup Spreadsheet match with the team's calendar. There may be slight differences in the meeting names, meeting start/end times but if the majority of the data matches, consider the meetings a match. Perform the audit starting from the 1st of the next month.
**Important Note: Do not audit meetings with a `Does not repeat` value for `Meeting Recurs`**._

Access the `Calendar Event Audit` tab and complete the following
- [ ] in `Section 1: Add meeting data from team calendar`, add information about the meeting name in column A using the information on the team's calendar 
   - on the team's calendar, select the meeting you want to audit, then select the pencil icon to access the details about the meeting
   - fill out columns C through R (columns O and P will auto fill if `YES` is selected for column N)
     - if any meeting in column A is not on the team's calendar, fill only column C by selecting "NO"
     - to fill out column J `Zoom Account`, use the following: 
       - if the Zoom account is not mentioned, select `Unknown`
       - if you know that it is a team member's personal account, select `Personal`
       - if the link starts with: `https://us02web.zoom.us/j/445145****?`, select `Bonnie's Zoom`
   - once all the information for the meeting has been added, select the `X` next to the meeting name  on the team's calendar to exit the details window
- [ ] in `Section 2: Add meetings that are on the team calendar but not in Section 3`, add information about meetings on the team's calendar that are not listed in `Section 1`
   - on the team's calendar, select the meeting you want to edit, then select the pencil icon to access the details about the meeting
   - fill out columns D through R, using the same criteria as above for column J
   - once all the information for the meeting has been added, select the `X` next to the meeting name  on the team's calendar to exit the details window

### Close out this task
- [ ] You are done with all the steps in this task. Close it out in the main body of the issue
   - check the box for `Perform Calendar Event Audit` in the `Audit` action items of this issue
   - remove `status: needs calendar event audit` label
   - close the tabs you just opened (wiki, spreadsheet, calendar)
   - hide this comment as RESOLVED, you are finished with this step
```