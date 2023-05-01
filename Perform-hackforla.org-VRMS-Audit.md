# Perform hackforla.org/VRMS Audit

Copy the following block of instructions into a new comment on your issue and follow them.

```
## Perform hackforla.org/VRMS Audit

### Project specific steps (scroll down for CoP specific steps)
- [ ] Open Resource(s)
 - open resource 2.0
 - access https://www.hackforla.org/projects
 - locate your project card and access the project's page
 - view side by side
 - copy the URL for your project's page
 - on the `Details` sheet in resource 2.0, replace the text that says `https://www.hackforla.org/projects/[Replace PROJECT-NAME]`, in B5 with the URL
### Compare meetings in the Zoom Setup spreadsheet against meetings that appear on the HackforLA website 
_In this step, you will determine if the meetings in the Zoom Setup Spreadsheet match with the project's page. There may be slight differences in the meeting names, meeting start/end times but if the majority of the data matches, consider the meetings a match.
**Important Note: Do not audit meetings with a `Does not repeat` value for `Meeting Recurs`**._
Access the `hackforla.org/VRMS` tab and complete the following
- [ ] in `Section 1`, which is dependent on data in `Section 4`
 - if there is meeting data in `Section 4`, check that columns A and B are hidden (column C is the first column you will see)
 - if there is meeting data in `Section 4`, check that the value in cell B2 is set to `NO`

- [ ] In Section 2
----> here
_You will match meetings in the Zoom Setup spreadsheet with the project's page and add relevant data._
- [ ] for each meeting in column C, fill out columns G through I using the information on the project's page for the matching meeting
   - if any meeting in column C is not on the project's page, fill only column G by selecting "NO"
#### In the Section 3
_You will determine if there are meetings on the project's page that are not in the Zoom Setup spreadsheet and add relevant data._
- [ ] fill out columns D through I (skip column G) for meetings that appear on the project's page but are not in column C of Section 1

### CoP specific steps
#### Open Resource
- [ ] open resource 3.0
- [ ] open the URL https://www.hackforla.org/communities-of-practice
- [ ] find the CoP
- [ ] view side by side
- [ ] on the Details sheet in resource 3.0, replace the text that says `https://www.hackforla.org/projects/[Replace PROJECT-NAME]`, in B6 with `https://www.hackforla.org/communities-of-practice`

#### Access the `hackforla.org-VRMS` tab (There are 3 sections in this sheet)
_In this step, you will determine if the meetings in the Zoom Setup Spreadsheet match with the CoP's page. There may be slight differences in the meeting names, meeting start/end times but if the majority of the data matches, consider the meetings a match.
**Important Note: Do not audit meetings with a `Does not repeat` value for `Meeting Recurs`**._

#### In Section 1
- [ ] check the `No events on website (check if applicable, which completes VRMS audit)` box if there's no meeting data on the CoP's page
#### In Section 2
_You will match meetings in the Zoom Setup spreadsheet with the CoP's page and add relevant data._
- [ ] for each meeting in column C, fill out columns G through I using the information on the CoP's page for the matching meeting
   - if any meeting in column C is not on the CoP's page, fill only column G by selecting "NO"
#### In Section 3 
_You will determine if there are meetings on the CoP's page that are not in the Zoom Setup spreadsheet and add relevant data._
- [ ] fill out columns D through I (skip column G) for meetings that appear on the CoP's page but are not in column C of Section 1

### Close out this task
_You are done with all the steps in this task. You will now close it out in the main body of the issue._
- [ ] check the box for `Perform hackforla.org/VRMS Audit` in the `Audit` action items of this issue
- [ ] remove the `status: needs hackforla.org/VRMS audit` label
- [ ] close the tabs you just opened (wiki, spreadsheet, website)
- [ ] hide this comment as RESOLVED, you are finished with this step
```