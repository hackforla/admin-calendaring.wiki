# Setup Automation Formulas for the Audit

Copy the following block of instructions into a new comment on your issue and select the green `Comment` button to create the comment. Follow the instructions in the comment you just created.

````
## Set up Automation Formulas
- [ ] Open Resource(s)
   - open resource 2.0 in a new window
   - setup side by side view with the issue window

_You will be accessing different sheets/tabs in resource 2.0 during this process to set them up for the audit._

### Set up the `Overall Audit` Sheet
Access the `Overall Audit` tab and complete the following
- [ ] Update formatting
   - change the column name in Col C to `Name of Meeting in Zoom Setup Spreadsheet`
   - change the column name in Col E to `In Zoom Setup Spreadsheet`
   - remove the sheet filter by selecting the green funnel in the tool bar
- [ ] Insert Columns
   - insert 6 columns to the right of column M
- [ ] Add column names
   - name column N `Auto Notes`
   - name column O `Changes Required`
- [ ] Add formulas

 - copy and paste the following formula in cell N2, and copy it till the last row (select cell N2, hover over the small blue square or circle, grab the `+` symbol and drag it till the last row)
```
=TEXTJOIN(CHAR(10),TRUE,IF(AND(C2='hackforla.org-VRMS'!D3,C2='Calendar Event Audit'!A4,C2='Zoom Accounts Audit'!B4),'hackforla.org-VRMS'!M3&Char(10)&'Calendar Event Audit'!V4&Char(10)&'Zoom Accounts Audit'!L4&Char(10),""))
```
  - copy and paste the following formula in cell O2, and copy it till the last row (select cell O2, hover over the small blue square or circle, grab the `+` symbol and drag it till the last row)
```
=TEXTJOIN(CHAR(10),TRUE,IF(AND(C2='hackforla.org-VRMS'!C4,C2='Calendar Event Audit'!A4,C2='Zoom Accounts Audit'!B4),'hackforla.org-VRMS'!N3&Char(10)&'Calendar Event Audit'!W4&Char(10)&'Zoom Accounts Audit'!M4&Char(10),""))
```
_You are done with this tab_

### Set up the `Next Steps` Sheet 
Access the `Next Steps` tab and complete the following
- [ ] Set up `Section 1.1: Meeting Audit Results`
   - delete all rows without any meeting names except for one
 (_Cells that have a formula are filled in light grey_)
   - check that the formula in column E is copied till the last row with a meeting name in this section
- [ ] Set up `Section 1.2: Meetings with 'Does not Repeat' status`
 (_Cells that have a formula are filled in light grey_)
   - check that the first cell in this section has a formula
   - check that the formulas in columns C, D and E are copied till the last row in this section
- [ ] Set up `Section 1.3: Meetings not in the Zoom Setup Spreadsheet but mentioned in`
 (_Cells that have a formula are filled in light grey_)
   - check that the formula in column E is copied till the last row across all subsections
   - check that the first cell in `Section 1.3.1` has a formula
   - check that the first cell in `Section 1.3.2` has a formula
   - check that the first cell in `Section 1.3.3` has a formula

_You are done with this tab._

### Set up the `Calendar Event Audit` Sheet
Access the `Calendar Event Audit` tab and complete the following
- [ ] Set up `Section 1: Add meeting data from team calendar`
   - check that column A has been auto filled
   - if there is a `#REF!` error in cell A3, hover over it and select the green `Allow access` button
   - delete all rows without any meeting names except for one
 (_Cells that have a formula are filled in light grey_)
   - check that the formula in column B is copied till the last row with a meeting name in this section 
   - check that the formula in column J is copied till the last row with a meeting name in this section
   - check that the formula in column L is copied till the last row with a meeting name in this section
   - check that the formula in column Q is copied till the last row with a meeting name in this section
   - check that the formula in column R is copied till the last row with a meeting name in this section
   - check that the values for column U changed to `YES`
   - check that the formula in column V is copied till the last row with a meeting name in this section
   - check that the formula in column W is copied till the last row with a meeting name in this section
   - check that column X has been auto filled
- [ ] Set up `Section 3: Data Pulled From Zoom Setup Spreadsheet`
   - check that columns A,D,E,F,H and J have been auto filled
   - delete all rows without any meeting names except for one (SHIFT+CRTL+down arrow will select all empty rows)
- [ ] In cell C1, add the cell number of the first cell with a meeting name in column A of Section 3

_You are done with this tab._

### Set up the `Zoom Accounts Audit` Sheet
Access the `Zoom Accounts Audit` tab and complete the following
- [ ] Set up `Section 3: Data Pulled from Zoom Setup Spreadsheet`
   - check that column B through H have been auto filled
   - delete all empty rows except the last one
- [ ] Set up `Section 1: Meeting data from Zoom accounts`
   - select the down arrow next to `Team` in column H
   - under `Filter by values`, search for your project or CoP name or initials
   - unselect your project name so that the checkmark next to it disappears
   - select `OK`
   - select the data starting from the first cell in column A till the green border of the filter, the second last cell in column H (_do not cross over into Section 2 or column I_)
   - right click and select `Delete selected rows`
   - select the funnel next to `Team` in column G
   - under `Filter by values`, select `Select All` (only your project's name should appear)
   - select `OK`
   - undo the sheet filter by selecting the green funnel in the tool bar
- [ ] move the meeting names in column A of Section 1 up or down to match the sequence of meeting in column B of Section 3. (_It is very likely that the names will not match, so try to match the `Day of the week` and `Meeting Time Start (Pacific Time)`, etc. of meetings that sound similar._)
   - move the rows up or down to place a meeting in the right order (to match with column B of Section 3)
   - add a row for a meeting that is not listed in column A but appears in column B of Section 3
- [ ] add automation formulas (_As you go through these steps, some cells may turn red. That is expected. If any `!REF` errors pop up during these steps, ignore them. They should be resolved after the last action item for this tab is complete._)
   - add an `=` sign before the function in cell B2
   - press `Enter` at the end of the formula to save
   - check that the values for column I changed to `YES`
   - delete all rows without data except for one
 
 - paste the following formula in column J and copy it till the last row with data
```
=IF(A4<>"","YES","NO")

```
   - paste the following formula in column K and copy it till the last row with data
```
=IFS(G4="", "", AND(G4<>"",OFFSET(INDIRECT($B$1),ROW()-ROW($G$4),5)=G4), "YES", TRUE, "NO")

```
   - paste the following formula in column L and copy it till the last row with data
```
=IF(B4="","",TEXTJOIN(Char(10),TRUE,IF(K4="NO",Categories!$E$9,""),IF(J4="NO",Categories!$E$13,""),IF(AND(A4<>"",A4<>N4),Categories!$E$22,""),IFS(E4="","",AND(E4<>"",TRIM(OFFSET(INDIRECT($B$1),ROW()-ROW($E$4),3))<>TRIM(E4)),Categories!$E$27,TRUE,""),IFS(F4="","",AND(F4<>"",TRIM(OFFSET(INDIRECT($B$1),ROW()-ROW($F$4),4))<>TRIM(F4)),Categories!$E$24,TRUE,""),IFS(C4="","",AND(C4<>"",OFFSET(INDIRECT($B$1),ROW()-ROW($C$4),1)<>C4),Categories!$E$26,TRUE,"")))
```
   - paste the following formula in column M
```
=IF(B4="","",TEXTJOIN(Char(10),TRUE,IF(K4="NO",Categories!$H$9,""),IF(J4="NO",Categories!$H$13,""),IF(AND(A4<>"",A4<>N4),Categories!$H$22&A4&" to "&N4,""),IFS(E4="","",AND(E4<>"",TRIM(OFFSET(INDIRECT($B$1),ROW()-ROW($E$4),3))<>TRIM(E4)),Categories!$H$27,TRUE,""),IFS(F4="","",AND(F4<>"",TRIM(OFFSET(INDIRECT($B$1),ROW()-ROW($F$4),4))<>TRIM(F4)),Categories!$H$24,TRUE,""),IFS(C4="","",AND(C4<>"",OFFSET(INDIRECT($B$1),ROW()-ROW($C$4),1)<>C4),Categories!$H$26,TRUE,"")))

```
- [ ]  cell B1, add the cell number of the first cell with a meeting name in column B of Section 3

- [ ] Set up `Section 2: Meetings that are in a Zoom account not in the Zoom Setup Spreadsheet`
   - check that meeting names and related data from Section 1 with a meeting name in column A and no meeting name in column B has been moved to this section

_You are done with this tab._

### Set up the `hackforla.org-VRMS` Sheet
Access the `hackforla.org-VRMS` tab and complete the following
- [ ] Get meeting data
   - select the menu item `Get Data` and then select `Get Recurring Events`
- [ ] Set up `Section 1` 
   - columns A and B should auto hide if the `Get Recurring Events` found and pulled meetings into `Section 4`
- [ ] Set up `Section 2: Meetings in the Zoom Setup Spreadsheet`
   - check that column C has the value 'NO' for meeting names in column D (these values will change as the audit is performed in a later step)
   - check that column D, E, F and G have been auto filled
   - check that the values for column L changed to `YES` for each meeting name in column D
   - check that the column M has the message `VRMS Audit: meeting in Zoom Setup spreadsheet but not on HfLA website` displayed for every meeting name in column D (these values will change as the audit is performed in a later step)
   - check that column N has the message `- Update VRMS/hackforla.org: update the meeting in VRMS to add meeting` displayed for every meeting name in column D (these values will change as the audit is performed in a later step)
   - delete all rows without any data except for one
- [ ] Set up `Section 4`
   - check that the formula in column M and N is copied till the last row with a meeting name in column D in this section (cells with formulas will turn light grey)

_You are done with this tab._

### Close out this task
- [ ] You are done with all the steps in this task. Close it out in the main body of the issue
   - check the box for `Setup Automation Formulas for the Audit` in the `Admin Prep` action items of this issue
   - remove `status: needs automation formulas` label
   - close the tabs you just opened (wiki, spreadsheet)
   - hide this comment as RESOLVED, you are finished with this step
````
