# Setup Automation Formulas for the Audit
Copy the following block of instructions into a new comment on your issue and follow them.

````
## Set up Automation Formulas
- [ ] open resource 3.0 in a new window
- [ ] view side by side with the issue window

_You will be accessing different /sheets/tabs in resource 3.0 during this process to set them up for the audit_

### Set up the `Overall Audit` Sheet
Access the `Overall Audit` tab
#### Formatting
- [ ] change the column name in Col C to `Name of Meeting in Zoom Setup Spreadsheet`
- [ ] change the column name in Col E to 'In Zoom Setup Spreadsheet'
- [ ] remove the sheet filter by selecting the green funnel in the task bar
#### Remove Validation in Column J
- [ ] select column J
- [ ] right click and select `Data Validation`
- [ ] select the rule for column J in the panel that opens up
- [ ] select `Remove Rule`
- [ ] select the `X` next to the `Data validation rules` at the top of the panel
#### Hide and Insert Columns
- [ ] hide columns D, L, M*
- [ ] insert 6 columns to the right of column U
- [ ] name column V `Auto Notes`
- [ ] name column W `Changes Required`
#### Add Formula
- [ ] copy and paste the following formula in cell V2, and copy it till the last row (select cell V2, hover over the small blue square, grab the `+` symbol and drag it till the last row)
```
=TEXTJOIN(CHAR(10),TRUE,IF(AND(C2='hackforla.org-VRMS'!C4,C2='Calendar Event Audit'!A4,C2='Zoom Accounts Audit'!B4,C2='Slack Audit'!B3),'hackforla.org-VRMS'!K4&Char(10)&'Calendar Event Audit'!U4&Char(10)&'Zoom Accounts Audit'!L4&Char(10)&'Slack Audit'!AA3&Char(10),""))
```
- [ ] copy and paste the following formula in cell W2, and copy it till the last row (select cell V2, hover over the small blue square, grab the `+` symbol and drag it till the last row)
```
=TEXTJOIN(CHAR(10),TRUE,IF(AND(C2='hackforla.org-VRMS'!C4,C2='Calendar Event Audit'!A4,C2='Zoom Accounts Audit'!B4,C2='Slack Audit'!B3),'hackforla.org-VRMS'!L4&Char(10)&'Calendar Event Audit'!V4&Char(10)&'Zoom Accounts Audit'!M4&Char(10)&'Slack Audit'!AB3&Char(10),""))
```
_You are done with this tab_

### Set up the `Next Steps` Sheet (This sheet is divided into 2 sections)
Access the `Next Steps` tab
#### In Section 1
- [ ] select cell A3, select enter twice (the first meeting name should appear)
- [ ] copy the formula till the last row with a meeting name
- [ ] select cell B3, select enter twice (the error should disappear)
- [ ] copy the formula till the last row with a meeting name
- [ ] select cell B3, select enter twice (the error should disappear)
- [ ] copy the formula till the last row with a meeting name
- [ ] delete all rows without any meeting names except for one

_You are done with this tab._

### Set up the `Calendar Event Audit` Sheet (This sheet is divided into 3 sections)
Access the `Calendar Event Audit` tab
#### In Section 1
- [ ] check that column A has been auto filled
   -  if there is a `#REF!` error in cell A3, hover over it and select the green `Allow access` button
- [ ] delete all rows without any meeting names except for one
- [ ] check that the values for column T changed to `YES`
- [ ] check that the formula in column U is copied till the last row with a meeting name in this section
- [ ] check that the formula in column U is copied till the last row with a meeting name in this section
- [ ] check that column W has been auto filled
#### In Section 3
- [ ] check that columns A,D,E,F,H and J have been auto filled
- [ ] delete all rows without any meeting names except for one
#### In cell B1
- [ ] add the cell number of the first auto filled cell in column A of Section 3

_You are done with this tab._

### Set up the `Zoom Accounts Audit` Sheet (This sheet is divided into 3 sections)
Access the `Zoom Accounts Audit` tab
#### In Section 1
Delete all the data that is not related to your project from this sheet
- [ ] select the down arrow next to `Team` in column H
- [ ] under `Filter by values`, search for your project or CoP name or initials or short name*
- [ ] unselect your project name so that the checkmark next to it disappears
- [ ] select `OK`
- [ ] select the data starting from the first cell in column A till the green border of the filter, the second last cell in column H (do not cross over into Section 2)
- [ ] right click and select `Delete selected rows`
- [ ] select the funnel next to `Team` in column G
- [ ] under `Filter by values`, select `Select All` (only your project's name should appear)
- [ ] select `OK`
- [ ] undo the sheet filter by selecting the green funnel in the tool bar
- [ ] in column K, copy the formula till the last row with data
#### In Section 3
- [ ] check that column B through H have been auto filled
- [ ] delete all empty rows except the last one
#### In Section 1 again
_In this step, the meeting names in column A of Section 1 will be moved around to match the sequence of meeting in column B of Section 3. It is very likely that the names will not match, so try to match the `Day of the week` and `Meeting Time Start (Pacific Time)`, etc. of meetings that sound similar._
- [ ] move the rows up or down to place a meeting in the right order (to match with column B of Section 3)
- [ ] move the rows that have data in column A but not in column B to the end
- [ ] add a row for a meeting that is not listed in column A but appears in column B of Section 3
_Next, formulas will be added_
- [ ] add an `=` sign before the function in cell B2
- [ ] press `Enter` at the end of the formula to save
- [ ] check that the values for column I changed to `YES`
- [ ] delete all rows without data except for one
- [ ] paste the following formula in column J and copy it till the last row with data
```
=IF(A4<>"","YES","NO")

```
- [ ] paste the following formula in column K and copy it till the last row with data
```
=IFS(G4="", "", AND(G4<>"",OFFSET(INDIRECT($B$1),ROW()-ROW($G$4),5)=G4), "YES", TRUE, "NO")

```
- [ ] paste the following formula in column L and copy it till the last row with data
```
=IF(B4="","",TEXTJOIN(Char(10),TRUE,IF(K4="NO",Categories!$E$9,""),IF(J4="NO",Categories!$E$13,""),IF(AND(A4<>"",A4<>N4),Categories!$E$22,""),IFS(E4="","",AND(E4<>"",TRIM(OFFSET(INDIRECT($B$1),ROW()-ROW($E$4),3))<>TRIM(E4)),Categories!$E$27,TRUE,""),IFS(F4="","",AND(F4<>"",TRIM(OFFSET(INDIRECT($B$1),ROW()-ROW($F$4),4))<>TRIM(F4)),Categories!$E$24,TRUE,""),IFS(C4="","",AND(C4<>"",OFFSET(INDIRECT($B$1),ROW()-ROW($C$4),1)<>C4),Categories!$E$26,TRUE,"")))
```
- [ ] paste the following formula in column M
```
=IF(B4="","",TEXTJOIN(Char(10),TRUE,IF(K4="NO",Categories!$H$9,""),IF(J4="NO",Categories!$H$13,""),IF(AND(A4<>"",A4<>N4),Categories!$H$22&A4&" to "&N4,""),IFS(E4="","",AND(E4<>"",TRIM(OFFSET(INDIRECT($B$1),ROW()-ROW($E$4),3))<>TRIM(E4)),Categories!$H$27,TRUE,""),IFS(F4="","",AND(F4<>"",TRIM(OFFSET(INDIRECT($B$1),ROW()-ROW($F$4),4))<>TRIM(F4)),Categories!$H$24,TRUE,""),IFS(C4="","",AND(C4<>"",OFFSET(INDIRECT($B$1),ROW()-ROW($C$4),1)<>C4),Categories!$H$26,TRUE,"")))

```
#### In cell B1
- [ ] add the cell number of the first auto filled cell in column B of Section 3

_You are done with this tab._

### Set up the `hackforla.org-VRMS` Sheet (This sheet is divided into 3 sections)
Access the `hackforla.org-VRMS` tab
#### In Section 2
- [ ] check that column C, D, E and F have been auto filled
- [ ] delete all rows without data except for one
- [ ] check that the values for column J changed to `YES`
- [ ] check that the formula in columns K and L is copied till the last filled row in this section
#### In Section 3
- [ ] check that the formula in column K and L is copied till the last row in this section

_You are done with this tab._

### Set up the `Slack Audit` sheet
Access the `Slack Audit` tab
#### In Section 1
- [ ] check that columns B through F have been auto filled
- [ ] add channel names to column A
_ For this step, we will be pasting data from the `Details` sheet into column A of the `Slack Audit` sheet repeatedly. The number of repetitions will be equal to the number of Slack channels minus one as the first channel name is already pasted in. Channel names can be found under cell B14 (`Slack Channel Names`)._

Please see the before and after screenshots below so you have an understanding of what needs to be done.
<details>
  <summary>Before</summary>
  <img src="https://user-images.githubusercontent.com/75643389/227306195-4d4eaf5a-0feb-4eac-b01e-f6c9fa776b3d.png">
</details> 
<details>
  <summary>After</summary>
 <img src="https://user-images.githubusercontent.com/75643389/227311711-eb3854fe-3889-4ee5-a000-3f17495ec3a1.png">
</details>

- [ ] in the `Slack Audit` sheet, copy the channel name in cell A3 till the last cell with corresponding data in column B (each meeting name in column B should have the same channel name in column A)
- [ ] repeat the following for each remaining channel name
   - [ ] copy the channel name from the `Details` tab and paste it into the next empty cell in column A of the `Slack Audit` sheet
   - [ ] copy the same channel name into the cells below as many times as the first channel name/number of meetings in column B
- [ ] paste the following formula in the first empty cell in column B and copy it till the last row with corresponding data in column A
```
=IFERROR(FILTER(B3:F3,OFFSET(A3,ROW()-ROW(A3),0)<>"",OFFSET(A3,ROW()-ROW(A3),0)<>A3),"")
```
- [ ] after all channel names have been added, - [ ] delete all rows without data except for one

_You are done with this tab._

### Add Remaining Formulas to `Overall Audit` Sheet
Access the `Overall Audit` tab
#### In column N,
- [ ] add an `=` sign in N2
- [ ] access the `Zoom Accounts Audit` tab
- [ ] select the first cell in column J in Section 1
- [ ] press `Enter` to save
- [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
#### In column O,
- [ ] add an `=` sign in O2
- [ ] access the `Zoom Accounts Audit` tab
- [ ] select cell A4
- [ ] press `Enter` to save
- [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
#### In column P,
- [ ] add an `=` sign P2
- [ ] access the `Calendar Events Audit` tab
- [ ] select cell B4
- [ ] press `Enter` to save
- [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
#### In column Q,
- [ ] add an `=` sign Q2
- [ ] access the `Calendar Events Audit` tab
- [ ] select cell C4
- [ ] press `Enter` to save
- [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
#### In column R,
- [ ] copy and paste the following formula in cell R2*
```
=IF(OR('Slack Audit'!E3="YES",'Slack Audit'!I3="YES",'Slack Audit'!M3="YES",'Slack Audit'!Q3="YES",'Slack Audit'!U3="YES"),"YES","NO")
```
- [ ] press `Enter` to save
- [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
#### In column S,
- [ ] copy and paste the following formula in cell S2*
```
=TEXTJOIN(",",TRUE,IF('Slack Audit'!G3="YES",'Slack Audit'!H3,""),IF('Slack Audit'!K3="YES",'Slack Audit'!L3,""),IF('Slack Audit'!O3="YES",'Slack Audit'!P3,""),IF('Slack Audit'!S3="YES",'Slack Audit'!T3,""),IF('Slack Audit'!W3="YES",'Slack Audit'!X3,""))
```
- [ ] press `Enter` to save
- [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
#### In column T,
- [ ] add an `=` sign T2
- [ ] access the `hackforla.org-VRMS` tab
- [ ] select cell G
- [ ] press `Enter` to save
- [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
#### In column U,
- [ ] add an `=` sign U2
- [ ] access the `hackforla.org-VRMS` tab
- [ ] select cell H4
- [ ] press `Enter` to save
- [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
### Close out this task
- [ ] check the box for `Setup Automation Formulas for the Audit` in the Action items of this issue
- [ ] remove `status: needs automation formulas` label
- [ ] close the tabs you just opened (wiki, spreadsheet)
- [ ] hide this comment as RESOLVED, you are finished with this step
````
