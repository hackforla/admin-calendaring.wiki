# Create and send message to PMs via Slack

Copy the following block of instructions into a new comment on your issue and follow them.

````
## Create and send message to PMs via Slack
### Create a comment on the audit issue
- [ ] in the empty comment below this one, paste the following `### Post Audit Messaging` heading
- [ ] select the green `Comment` button
- [ ] copy the `### Post Audit Messaging` comment link
### Paste comment link in Meeting Data Audit and Reconciliation
- [ ] open resource 3.0 (in a new tab)
- [ ] paste it into cell B11 in the `Details` tab
### Create Post Audit Messaging Document
_In this step, you will create a customized message to send to the PMs of the project or CoP, informing them of the next steps. Please note that you will NOT be sending emails, but will only copy the message shown in the preview and paste it into the `Post Audit Messaging` comment and then Slack._
- [ ] create the message
   - open [Template for Post Audit Messaging](https://docs.google.com/document/d/1JBaV6On9hAJnpH9OoUw3pt-KMcYSo0bEWkUgtIHDzCw/edit) (open in new tab)
   - in the right side panel, select the mail merge icon <img src="https://user-images.githubusercontent.com/75643389/227968885-48aa4e40-ff9f-4200-8931-b888004388ee.png" width="20" height="20">
   - in the panel that opens up, select `Emails`
   - choose `SELECT` next to `Select recipients`
   - type/paste the name of resource 3.0 in the search bar and select enter
   - link the spreadsheet by double clicking on the name or  choosing `SELECT`
   - in the right side panel, select the down arrow under `Selected sheet` and select `MailMergeData`
   - select `NEXT`
   - *DO NOT select `SEND EMAILS`*
   - select `Preview`
   - inside the preview window, copy the message (`CRTL+A`)
- [ ] paste the message in the `Post Audit Messaging` comment
   - select `Edit` for the `Post Audit Messaging` comment in the issue
   - paste the message in the comment (`CRTL+V)
   - select `Update Comment`
### Send message on Slack
- [ ] copy the message under `Slack Messaging` from the `Post Audit Messaging` comment
- [ ] access the appropriate project or CoP channel on Slack
- [ ] paste the copied message
- [ ] send the message
### Close out this task
- [ ] check the box for `Create and send message to PMs via Slack` in the Action items of this issue
- [ ] remove `status: needs post audit messaging` label
- [ ] move the issue to the `Questions/Review` on the project board
- [ ] close the tabs you just opened (wiki, document, message preview window and spreadsheet)
- [ ] hide this comment as RESOLVED, you are finished with this step
````