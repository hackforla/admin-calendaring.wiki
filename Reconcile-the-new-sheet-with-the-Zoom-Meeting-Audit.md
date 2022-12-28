# Reconcile the new sheet with the Zoom Meeting Audit

Copy the following block of instructions into a new comment on your issue and follow them.

```
#### Reconcile the new sheet with the Zoom Meeting Audit
- [ ] open resource 2.0 in a new tab
- [ ] open resource 3.0 in a new window
- [ ] view side by side
- [ ] create a filter for your project in resource 2.0
    - [ ] go to the All Zooms tab in `CAL: Zoom meeting audit` (resource 2.0)
    - [ ] select the green down arrow next to Team in column E
    - [ ] under `Filter by values`, select `Clear`
    - [ ] search for your project name name in the search bar
    - [ ] select your project name so that a tick appears next to it
    - [ ] select `OK`
- [ ] repeat for each Zoom Account
   - [ ] create a filter for Zoom# in `CAL: Zoom meeting audit` (resource 2.0)
      - [ ] in the All Zooms tab, select the green down arrow next to Zoom# in column A
      - [ ] under `Filter by values`, select `Clear`
      - [ ] select the Zoom account you want to work on first, so that a tick appears next to it
      - [ ] select `OK`
  - [ ] create a filter for Zoom Account in resource 3.0
     - [ ] go to the Audit tab in resource 3.0
     - [ ] select the green down arrow next to Zoom Account in column R
     - [ ] under `Filter by values`, select `Clear`
     - [ ] select the same Zoom account you selected in `CAL: Zoom meeting audit` (resource 2.0) , so that a tick appears next to it
     - [ ] select `OK`
  - [ ] for meetings that match in both resources, fill in the following corresponding data from `CAL: Zoom meeting audit` (resource 2.0) into resource 3.0
     - [ ] Zoom Account
     - [ ] What the Zoom Meeting Title Currently says
     - [ ] Meeting Weekday
  - [ ] for meetings that are in the Zoom Setup Spreadsheet but not in the Zoom meeting audit spreadsheet
     - [ ] Select NO for the Zoom Account column (F)
  - [ ] for meetings that are in the Zoom meeting audit spreadsheet but not in the Zoom Setup spreadsheet
     - [ ] add a new row for each missing meeting
        - [ ] select `NO` for Zoom Sheet(this sheet)
        - [ ] fill in the following corresponding data from resource 2.0 into resource 3.0
           - [ ] Zoom Account
           - [ ] What the Zoom Meeting Title Currently says
           - [ ] Meeting Weekday
           - [ ] Meeting Time Start (Pacific Time)
           - [ ] Meeting Time End (Pacific Time)
           - [ ] Meeting Recurs
           - [ ] Zoom Account
           - [ ] Notes (Add the following text: Meeting in Zoom Meeting Audit but not in this spreadsheet)
- [ ] undo all filters
- [ ] check the box for Reconcile the new sheet with the Zoom Meeting Audit in the Action items of this issue
- [ ] remove the `status: needs Zoom reconciliation` label
- [ ] close the tabs you just opened (wiki, spreadsheets)
- [ ] hide this comment as RESOLVED, you are finished with this step
```