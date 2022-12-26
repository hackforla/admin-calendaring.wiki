# Reconcile the new sheet with the Calendar Event Audit Tab

Copy the following block of instructions into a new comment on your issue and follow them.

```
#### Reconcile the sheet with the Calendar Event Audit Tab
 - [ ] open resource 3.0
    - [ ] access the Calendar Event Audit tab
 - [ ] duplicate resource 3.0
   - [ ] access the Audit tab
- [ ] view side by side
- [ ] for each event, fill in the following corresponding data from the Calendar Event Audit tab into the Audit tab
   - [ ] Team Calendar
   - [ ] What the Team Calendar Meeting Title Currently says
- [ ] if event on calendar is not on the Audit sheet
     - [ ] add a new row for each missing meeting and fill in the following corresponding data from the Calendar Event Audit Tab into the Audit tab
        - [ ] Zoom Sheet(this sheet) (choose NO)
        - [ ] Team Calendar
        - [ ] What the Team Calendar Meeting Title Currently says
        - [ ] Meeting Weekday
        - [ ] Meeting Time Start (Pacific Time)
        - [ ] Meeting Time End (Pacific Time)
        - [ ] Meeting Recurs
        - [ ] Zoom Account
        - [ ] Notes (Add the following text: Meeting is not in the Zoom Setup spreadsheet or any Zoom account)
- [ ] remove `status: ready for calendar event reconciliation` label
- [ ] add `status: ready for Slack reconciliation` label
- [ ] check the box for Reconcile the sheet with the Calendar Event Audit Tab in the Action items of this issue
- [ ] close the tabs you just opened (wiki, spreadsheets)
- [ ] hide this comment as RESOLVED, you are finished with this step

```