# Reconcile the Slack Audit Document with the Slack Audit Sheet

Copy the following block of instructions into a new comment on your issue and follow them.

```
## Reconcile the Slack Audit Document with the Slack Audit Sheet
### Open Resources
- [ ] open resource 4.0 in a new tab
   - [ ] access the `Slack Audit` tab (There are 2 sections in this sheet)
- [ ] open resource 2.0 in a new window
- [ ] view side by side
### Perform Reconciliation
#### In Section 1
- [ ] repeat for each channel
   - [ ] repeat for each meeting in channel
      - [ ] search for any kind of reference to the meeting in resource 2.0
      - [ ] update resource 4.0 (columns E to X) accordingly
         - [ ] select `Unknown` if the meeting day and/or recurrence are not mentioned
#### In Section 2
- repeat for each meeting in any channel in resource 2.0 that is not mentioned in column B of Section 1
  - [ ] add the channel name
  - [ ] leave columns B,C and D blank and add available data about the meeting (columns E to X)
     - [ ] copy and paste the meeting into Section 2 of the `Next Steps` tab, under `Slack Channels` , adding additional rows if needed
### Close out this task
- [ ] remove `Draft` from the file name in resource 2.0
- [ ] check the box for Reconcile the new sheet with the Slack Audit in the Action items of this issue
- [ ] remove
   - [ ] the `status: needs Slack reconciliation` label
   - [ ] the `reconciliation` label
- [ ] add the `recommendations` label
- [ ] close the tabs you just opened (wiki, spreadsheet, document)
- [ ] hide this comment as RESOLVED, you are finished with this step
```