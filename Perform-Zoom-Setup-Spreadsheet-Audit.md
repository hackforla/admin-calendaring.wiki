## Perform Zoom Setup Spreadsheet Audit
Copy the following block of instructions into a new comment on your issue and select the green `Comment` button to create the comment. Follow the instructions in the comment you just created.

```
## Perform Zoom Setup Spreadsheet Audit
### Purpose
In this step, you will determine if the meetings in the Zoom Setup spreadsheet match with the team calendar. There may be slight differences in the meeting names, meeting start/end times but if the majority of the data matches, consider the meetings a match.
### Task Outline
You will open resource 1.0 and access the `Zoom Setup Spreadsheet Audit` sheet, which has 3 sections. Only sections 1 and 3 should have data. You will copy data from `Section 3: Meetings in Zoom Setup Spreadsheet` and add it to `Section 2: Copy and Paste Meeting Details from Section 3 Here`.
### Task Details
- [ ] Close the wiki page you just opened
- [ ] Open resource
   - open resource 1.0 in a new window
   - set up side by side view with the issue window

_You will now copy and paste meeting data._
- [ ] In resource 1.0, access the `Zoom Setup Spreadsheet Audit`
- [ ] Add meeting data to `Section 2: Copy and Paste Meeting Details from Section 3 Here`
_The values in column P, Q and R will change as you perform this audit step_
  - start with the first meeting in column B of `Section 1: Meetings on the Team's Calendar` and find it's match in column B of `Section 3: Meetings in Zoom Setup Spreadsheet`
     - if you find the match
       - select `YES` in column A of `Section 3` for that meeting
       - copy the `Name of Meeting`, `Meeting Weekday`, `Meeting Time Start (Pacific Time)`, `Meeting Time End (Pacific Time)`, `Meeting Recurs`, `Zoom Account` and `What the Meeting Title Should Say (Auto)` for the meeting from section 3
       - paste the values into section 2 for the matching meeting starting from column I and ending at column O
    - if you don't find the match
      - leave I through O in `Section 2` empty in for that meeting
   - repeat these steps for every meeting in `Section 1`
- [ ] Identify meetings that are in the Zoom Setup spreadsheet but not on the team calendar
    - select `NO` in column A of `Section 3` if there isn't already a `YES` selected
- [ ] Close out this task
_You are done with all the steps in this task. Close it out in the main body of the issue_
   - check the box for `Perform Zoom Setup Spreadsheet Audit` in the `Audit` action items of this issue
   - remove `status: needs Zoom Setup spreadsheet audit` label
   - close the tabs you just opened (spreadsheet)
   - hide this comment as RESOLVED, you are finished with this step
```