# Import project's data from Zoom Setup (schedule) sheet into Resource 3.0

Copy the following block of instructions into a new comment on your issue and follow them.

```
#### Import project's data from Zoom Setup (schedule) sheet into Resource 3.0

- [ ] open resource 1.0 in a new window
- [ ] view side by side
- [ ] create a filter for your project
   - [ ] go to the Schedule tab in the Zoom Setup (resource 1.0)
   - [ ] select the green down arrow next to Project Name in column A
   - [ ] under `Filter by values`, select `Clear`
   - [ ] search for your project name in the search bar
   - [ ] select your project name so that  a tick appears next to it
   - [ ] select `OK`
- [ ] copy sheet into resource 3.0
   - [ ] right click on the Schedule sheet tab at the bottom
   - [ ] select `Copy to`
   - [ ] then select `Existing spreadsheet`
   - [ ] in the window that opens up, type the name of resource 3.0 and press enter
   - [ ] click on the file in the results
   - [ ] select `Insert`
   - [ ] then select `Open spreadsheet` in the pop up message
- [ ] remove irrelevant (other projects') data
   - [ ] rename the Copy of Schedule sheet to Audit
   - [ ] select the green funnel next to Project name in column A
   - [ ] under `Filter by values`, select `Select All`
   - [ ] unselect your project name so that the tick next to it disappears
   - [ ] select `OK`
   - [ ] select the data starting from A2 all the way to the end
   - [ ] right click and select `Delete selected rows`
   - [ ] select the green funnel next to Project name in column A
   - [ ] under `Filter by values`, select `Select All`
   - [ ] select `OK`
 - [ ] undo the filter in Zoom Setup (resource 1.0)
    - [ ] select the green funnel next to Project name in column A
    - [ ] under `Filter by values`, select `Select All`
    - [ ] select `OK`
- [ ] remove
   - [ ] `status: needs Zoom Setup data` label
   - [ ] `Admin Prep` label
- [ ] add
   - [ ] `Reconciliation` label
   - [ ] `status: needs Zoom reconciliation` label
   - [ ] `status: needs calendar event reconciliation` label
   - [ ] `status: needs Slack reconciliation` label
- [ ] check the box for Import project's data from Zoom Setup (schedule) sheet into Resource 3.0 in the Action items of this issue
- [ ] close the tabs you just opened (wiki, spreadsheets)
- [ ] hide this comment as RESOLVED, you are finished with this step
```