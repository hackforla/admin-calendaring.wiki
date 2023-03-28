# Reconcile the Slack Audit Document with the Slack Audit Sheet

Copy the following block of instructions into a new comment on your issue and follow them.

```
## Reconcile the Slack Audit Document with the Slack Audit Sheet
### Open Resources
- [ ] open resource 2.0 in a new tab
- [ ] open resource 3.0 in a new window
- [ ] view side by side
### Access the `Slack Audit` tab (There are 2 sections in this sheet)
_You will 
#### In Section 1
- [ ] repeat for each channel
   - [ ] repeat for each meeting in channel
      - [ ] search for any kind of reference to the meeting in resource 2.0
      - [ ] update resource 3.0 (columns G to Z) accordingly
         - [ ] select `Unknown` if the meeting day and/or recurrence are not mentioned
#### In Section 2
- repeat for each meeting in any channel in resource 2.0 that is not mentioned in column B of Section 1
  - [ ] add the channel name
  - [ ] leave columns C through F blank and add available data about the meeting (columns G to Z)

### Close out this task
_You are done with all the steps in this task. You will now close it out in the main body of the issue._

- [ ] remove `Draft` from the file name in resource 2.0
- [ ] check the box for ` Reconcile the Slack Audit document with the Slack Audit Sheet` in the `Reconciliation` action items of this issue
- [ ] remove
   - [ ] the `status: needs Slack reconciliation` label
   - [ ] the `reconciliation` label
- [ ] add the `recommendations` label
- [ ] close the tabs you just opened (wiki, spreadsheet, document)
- [ ] hide this comment as RESOLVED, you are finished with this step
```