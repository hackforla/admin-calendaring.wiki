# Set up Meeting Data Audit and Reconciliation Spreadsheet for the Audit

Copy the following block of instructions into a new comment on your issue and select the green `Comment` button to create the comment. Follow the instructions in the comment you just created.

```
## Set up Setup Meeting Data Audit and Reconciliation Spreadsheet for the Audit
### Purpose
In this step, you will set up the audit spreadsheet for your project/CoP's audit.

### Task Outline
You will open the audit spreadsheet in resource 1.0 and access different sheets to:
- perform a pre-audit check
- customize it for your project/CoP

### Task Details
- [ ] Close the wiki page you just opened
- [ ] Open Resource(s)
   - open resource 1.0 in a new window
   - setup side by side view with the issue window

_You will now be accessing the different sheets._
- [ ] Customize the `Details` sheet
_Access the `Details` tab and complete the following:_
   - in cell B6, add the URL for the audit spreadsheet (copy the URL from the address bar starting at `https:` till the `/` before `edit` and paste it in B6)
   - in cell B9, add the project or CoP name from the drop down
   - in cell B10, add the project or CoP name from the drop down
   - in cell B11, add the project or CoP name from the drop down
   - in cell B12, add the project or CoP initials from the drop down
   - in cell B13, check that there is at least one Slack handle (name preceded by @)
     - if there is a `#REF!` error, hover over it and select the green `Allow access` button
       - if cell B12 is still empty, please [follow these instructions](https://github.com/hackforla/admin-calendaring/wiki/Reach-the-Admin-Team) to contact the Admin team
       - [ ] add the `bug` label and do not proceed further

_You are done with this sheet._

- [ ] Check the `Next Steps` Sheet 
_Access the `Next Steps` tab and confirm the following (ignore any `#N/A` errors for now):_
  - In `Section 1.1: Meeting Audit Results`
     - all rows, except the last one, in columns D, E and F are light grey (have a formula)
  - In `Section 1.2: Meetings with 'Does not Repeat' status`
     - the first cell is light grey (has a formula)
     - all rows, except the last one, in columns D, E and F are light grey (have a formula)
  - In `Section 1.3: Meetings not in the Zoom Setup Spreadsheet but mentioned in and need to be deleted from`
     - the first cell in `1.3.1 Zoom Setup Spreadsheet` and all cells in column F, except the last, are light grey (have a formula)
     - the first cell in `1.3.2 Zoom Accounts` and all cells in column F, except the last, are light grey (have a formula)
     - the first cell in `1.3.3 hackforla.org/VRMS` and all cells in column F, except the last, are light grey (have a formula)

_You are done with this sheet._

- [ ] Check the `Team Calendar Events` Sheet
_Access the `Team Calendar Events` tab and confirm the following:_
  - all rows, except the last one, in columns L, M, P and Q are light grey (have a formula)

_You are done with this sheet._

- [ ] Check the `Zoom Setup Spreadsheet Audit` Sheet 
_Access the `Zoom Setup Spreadsheet Audit` tab and confirm the following (ignore any `#N/A` errors for now):_
  - In `Section 1: Meetings on the Team's Calendar` 
     - cell B3 is light grey (has a formula)
     - all rows, except the last one, in columns A, R, S and T are light grey (have a formula)
  - In `Section 3: Meetings in Zoom Setup Spreadsheet`
      - all rows, except the last one, in columns R, S and T are light grey (have a formula)

_You are done with this sheet._

- [ ] Check the `Zoom Accounts Audit` Sheet
_Access the `Zoom Accounts Audit` tab and confirm the following (ignore any `#N/A` errors for now):_
   - In `Section 1: Meetings on the Team's Calendar`
      - cell B3 is light grey (has a formula)
      - all rows, except the last one, in columns A, O, P and Q are light grey (have a formula)
      - cell R3 is light grey (has a formula)
   - In `Section 3: Meeting data from Zoom accounts`
      - all rows, except the last one, in columns O, P and Q are light grey (have a formula)

_You are done with this sheet._

- [ ] Check the `hackforla.org-VRMS` Sheet
_Access the `hackforla.org-VRMS` tab and confirm the following (ignore any `#N/A` errors for now):_
   - In `Section 1: Meetings on the Team's Calendar`
     - cell D3 is light grey (has a formula)
     - all rows, except the last one, in columns C, M, N and O are light grey (have a formula)
     - cell P3 is light grey (has a formula)
  - In `Section 3: Meetings on `
     - all rows, except the last one, in columns M, N and O are light grey (have a formula)

_You are done with this sheet._

- [ ] Close out this task
_You are done with all the steps in this task. Close it out in the main body of the issue_
   - check the box for `Set up Meeting Data Audit and Reconciliation Spreadsheet for the Audit` in the `Audit Prep` action items of this issue
   - remove the
     -  `status: needs spreadsheet set up` label
     -  `audit prep` label
   - add the `audit` label
   - close the tab you just opened (spreadsheet)
   - hide this comment as RESOLVED, you are finished with this step

```
````
TO DELETE
## Set up Setup Meeting Data Audit and Reconciliation Spreadsheet for the Audit
- [ ] Open Resource(s)
   - open resource 1.0 in a new window
   - setup side by side view with the issue window

_You will be accessing different sheets/tabs in resource 2.0 during this process to set them up for the audit._

### Set up the `Details` tab
Access the `Details` tab and complete the following
- [ ] add project or CoP name and initials in the `Details` tab
   - in cell B9, add the project or CoP name from the drop down
   - in cell B10, add the project or CoP name from the drop down
   - in cell B11, add the project or CoP name from the drop down
   - in cell B12, add the project or CoP initials from the drop down
- [ ] Allow access to external spreadsheet
   - in cell B12, check that there is at least one Slack handle (name preceded by @)
     - if there is a `#REF!` error, hover over it and select the green `Allow access` button
       - if cell B12 is still empty, please [follow these instructions](https://github.com/hackforla/admin-calendaring/wiki/Reach-the-Admin-Team) to contact the Admin team
       - [ ] add the `bug` label and do not proceed further

_You are done with this tab._

### Set up the `Overall Audit` Sheet
Access the `Overall Audit` tab and complete the following
- [ ] delete any empty row
   - this sheet should now be auto populated with meeting data
     - if there is meeting data, delete all extra (empty rows) except for one
     - if there is an error, please review [Errors and How To Resolve Them](https://github.com/hackforla/admin-calendaring/wiki/Errors-and-How-To-Resolve-Them) in a new tab
     - in case the error is unresolved and you have had to reach out to the Admin team
       - [ ] add the `bug` label and do not proceed further
- [ ] columns M and N are light grey and have data
   - there should be some autogenerated notes in these 2 columns (these values will change as the audit is performed in a later step)

_You are done with this tab_

### Set up the `Next Steps` Sheet 
Access the `Next Steps` tab and complete the following
- [ ] Set up `Section 1.1: Meeting Audit Results`
   - this sheet should now be auto populated with meeting data
     - if there is meeting data, delete all extra (empty rows) except for one
     - if there is an error, please review [Errors and How To Resolve Them](https://github.com/hackforla/admin-calendaring/wiki/Errors-and-How-To-Resolve-Them) in a new tab
     - in case the error is unresolved and you have had to reach out to the Admin team
       - [ ] add the `bug` label and do not proceed further
   - there should be some autogenerated notes in columns B and C for all rows with meeting data (these will get updated once the audit is complete)
   - column E should be light grey for all rows with meeting data (have a formula)
- [ ] Set up `Section 1.2: Meetings with 'Does not Repeat' status`
   - if there are any meetings with the `Does not Repeat` status they will appear in this section with data in columns A, B, C and D
     - the first cell in this section should be light grey (has a formula)
     - all rows in columns C, D and E, except the last one, should be light grey (have a formula)
- [ ] Set up `Section 1.3: Meetings not in the Zoom Setup Spreadsheet but mentioned in`
   - the first cell in `Section 1.3.1` should be light grey (has a formula)
   - the first cell in `Section 1.3.2` should be light grey (has a formula)
   - the first cell in `Section 1.3.3` should be light grey (has a formula)
   - all cells in column E, except the last, should be light grey (have a formula)

_You are done with this tab._

### Set up the `Calendar Event Audit` Sheet
Access the `Calendar Event Audit` tab and complete the following
- [ ] Set up `Section 1: Add meeting data from team calendar`
   - column A should be auto filled 
     - if there is an error, please review [Errors and How To Resolve Them](https://github.com/hackforla/admin-calendaring/wiki/Errors-and-How-To-Resolve-Them) in a new tab
       - in case the error is unresolved and you have had to reach out to the Admin team
         - [ ] add the `bug` label and do not proceed further
   - all rows in columns B, O, P, T and U, except the last one, should be light grey
   - the values for column S changed to `YES` for each meeting name in column A
   - column V should be auto filled
   - delete all rows without any meeting names except for one
- [ ] Set up `Section 2: Add meetings that are on the team calendar but not in Section 3`
   - all rows in columns O, P, S, T and U, except the last one, should be light grey
- [ ] Set up `Section 3: Data Pulled From Zoom Setup Spreadsheet`
   - columns A, E, F, G, I and J should be auto filled
   - delete all rows without any meeting names except for one (SHIFT+CRTL+down arrow will select all empty rows)
- [ ] In cell C1, replace the current cell number with the cell number of the first cell with a meeting name in column A of Section 3

_You are done with this tab._

### Set up the `Zoom Accounts Audit` Sheet
Access the `Zoom Accounts Audit` tab and complete the following
- [ ] Set up `Section 1: Meetings in the Zoom Setup Spreadsheet`
   - columns B through G should be auto filled
     - if there is an error, please review [Errors and How To Resolve Them](https://github.com/hackforla/admin-calendaring/wiki/Errors-and-How-To-Resolve-Them) in a new tab
       - in case the error is unresolved and you have had to reach out to the Admin team
         - [ ] add the `bug` label and do not proceed further
   - column A has the value 'NO' for meeting names in column B (these values will change as the audit is performed in a later step)
   - the values for column N changed to `YES` for each meeting name in column B
   - columns O and P are light grey and have data (these values will change as the audit is performed in a later step)
   - column Q should be auto filled
   - delete all rows without any data except for one
- [ ] Set up `Section 3: Meeting data from Zoom accounts`
   - columns B through G should be auto filled
     - if there is an error, please review [Errors and How To Resolve Them](https://github.com/hackforla/admin-calendaring/wiki/Errors-and-How-To-Resolve-Them) in a new tab
       - in case the error is unresolved and you have had to reach out to the Admin team
         - [ ] add the `bug` label and do not proceed further
   - column A has the value 'YES' for meeting names in column B (these values will change as the audit is performed in a later step)
   - columns O and P are light grey and have data (these values will change as the audit is performed in a later step)
   - delete all rows without any data except for one

_You are done with this tab._

### Set up the `hackforla.org-VRMS` Sheet
Access the `hackforla.org-VRMS` tab and complete the following
- [ ] Set up `Section 2: Meetings in the Zoom Setup Spreadsheet`
   - columns D through G should be auto filled
     - if there is an error, please review [Errors and How To Resolve Them](https://github.com/hackforla/admin-calendaring/wiki/Errors-and-How-To-Resolve-Them) in a new tab
       - in case the error is unresolved and you have had to reach out to the Admin team
         - [ ] add the `bug` label and do not proceed further
   - column C has the value 'NO' for meeting names in column D (these values will change as the audit is performed in a later step)
   - the values for column L changed to `YES` for each meeting name in column D
   - columns M and N are light grey and have data (these values will change as the audit is performed in a later step)
   - delete all rows without any data except for one
- [ ] Set up `Section 4`
   - select the menu item `Get Data` and then select `Get Recurring Events`
   - columns D through G should be auto filled
     - if there is an error, please review [Errors and How To Resolve Them](https://github.com/hackforla/admin-calendaring/wiki/Errors-and-How-To-Resolve-Them) in a new tab
       - in case the error is unresolved and you have had to reach out to the Admin team
         - [ ] add the `bug` label and do not proceed further
   - column C has the value 'YES' for meeting names in column D 
   - check that the formula in column M and N is copied till the last row with a meeting name in column D in this section (cells with formulas will turn light grey)
- [ ] Set up `Section 1` 
   - columns A and B should auto hide if the `Get Recurring Events` found and pulled meetings into `Section 4`

_You are done with this tab._

### Close out this task
- [ ] You are done with all the steps in this task. Close it out in the main body of the issue
   - check the box for `Setup Automation Formulas for the Audit` in the `Admin Prep` action items of this issue
   - remove `status: needs needs spreadsheet set up` label
   - close the tabs you just opened (wiki, spreadsheet)
   - hide this comment as RESOLVED, you are finished with this step
````
