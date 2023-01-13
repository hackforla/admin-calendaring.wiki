# Reconcile the Slack Audit Document with the Slack Audit Sheet - WIP

Copy the following block of instructions into a new comment on your issue and follow them.

```
#### Reconcile the Slack Audit Document with the Slack Audit Sheet

- [ ] open resource 2.0 in a new tab
   - [ ] access the `Slack Audit` tab
- [ ] open resource 3.0 in a new window
- [ ] view side by side
- [ ] repeat for each channel
   - [ ] repeat for each meeting in channel
      - [ ] search for any kind of reference to the meeting in resource 3.0
      - [ ] update resource 2.0 (columns E to X) accordingly
         - [ ] select `Unknown` if the meeting day and/or recurrence are not mentioned
   - [ ] if you come across a meeting in the channel in resource 3.0 that is not mentioned in column B of resource 2.0
      - [ ] under the section titled `Add meetings that don't match the Zoom Spreadsheet data below` in the `Slack Audit` tab
         - [ ] add the channel name
         - [ ] leave columns B,C and D blank and add available data about the meeting (columns E to X)
- [ ] remove `Draft` from the file name in resource 2.0
- [ ] check the box for Reconcile the new sheet with the Slack Audit in the Action items of this issue
- [ ] remove
   - [ ] the `status: needs Slack reconciliation` label
   - [ ] the `reconciliation` label
- [ ] add the `recommendations` label
- [ ] close the tabs you just opened (wiki, spreadsheet, document)
- [ ] hide this comment as RESOLVED, you are finished with this step
```