# Perform Zoom Accounts Audit

Copy the following block of instructions into a new comment on your issue and select the green `Comment` button to create the comment. Follow the instructions in the comment you just created.
```
## Perform Zoom Accounts Audit
- [ ] Open resource
   - open resource 1.0 in a new window
   - set up side by side view with the issue window
### Compare meetings in the Zoom Setup spreadsheet against the Zoom accounts
_In this step, you will determine if the meetings in the Zoom Setup Spreadsheet match with the Zoom accounts. There may be slight differences in the meeting names, meeting start/end times but if the majority of the data matches, consider the meetings a match._

Access the `Zoom Accounts Audit` tab and complete the following
- [ ] in `Section 2: Add Meeting Data from Section 3`, find matching meetings in `Section 3` and copy the data into columns H through M of `Section 2`
_The values in column C, M and N will change as you perform this audit step_
   - start with the first meeting in column B of `Section 1` and find it's match in `Section 3`
   - copy the `Name of Meeting`, `Zoom #`, `Day of the week`, `Meeting Time Start (Pacific Time)`, `Meeting Time End (Pacific Time)`, `Meeting Recurs` and paste (Crtl+Shift+V) the values into columns H through M in `Section 2`
   - if the meeting name is not in `Section 3`, leave the corresponding columns (H through M) empty in `Section 2` for that meeting
- [ ] in `Section 3`, indicate meetings that are in a Zoom account but not in the Zoom Setup spreadsheet
   - if there are any meetings in this section with no match in `Section 1` (you did not copy the data into columns H through K of `Section 2`), select `No` in column N for that meeting

### Close out this task
- [ ] You are done with all the steps in this task. Close it out in the main body of the issue
   - check the box for `Perform Zoom Accounts Audit` in the `Audit` action items of this issue
   - remove `status: needs Zoom accounts audit` label
   - close the tabs you just opened (wiki, spreadsheet)
   - hide this comment as RESOLVED, you are finished with this step
```