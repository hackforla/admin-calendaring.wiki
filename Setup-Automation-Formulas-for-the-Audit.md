# Setup Automation Formulas for the Audit
Copy the following block of instructions into a new comment on your issue and select the green Comment button to create the comment. Follow the instructions in the comment you just created.

````
## Set up Automation Formulas
### Open Resource(s)
- [ ] open resource 3.0 in a new window
- [ ] view side by side with the issue window

_You will be accessing different sheets/tabs in resource 3.0 during this process to set them up for the audit._

### Set up the `Overall Audit` Sheet
Access the `Overall Audit` tab
#### Formatting
- [ ] change the column name in Col C to `Name of Meeting in Zoom Setup Spreadsheet`
- [ ] change the column name in Col E to 'In Zoom Setup Spreadsheet'
- [ ] remove the sheet filter by selecting the green funnel in the tool bar
#### Remove Validation in Column J *SKIP*
- [ ] select column J
- [ ] right click and select `Data Validation`
- [ ] select the rule for column J in the panel that opens up
- [ ] select `Remove Rule`
- [ ] select the `X` next to the `Data validation rules` at the top of the panel
#### Insert Columns
- [ ] insert 6 columns to the right of column M
   - press `CTRL` and select cells H1 through M1
   - select `Insert` in the menu
   - select  click and select `Columns`
   - `Insert 6 columns right`
- [ ] name column N `Auto Notes`
- [ ] name column O `Changes Required`
#### Add Formula
- [ ] copy and paste the following formula in cell N2, and copy it till the last row (select cell N2, hover over the small blue square or circle, grab the `+` symbol and drag it till the last row)
```
=TEXTJOIN(CHAR(10),TRUE,IF(AND(C2='hackforla.org-VRMS'!C4,C2='Calendar Event Audit'!A4,C2='Zoom Accounts Audit'!B4,C2='Slack Audit'!B3),'hackforla.org-VRMS'!K4&Char(10)&'Calendar Event Audit'!U4&Char(10)&'Zoom Accounts Audit'!L4&Char(10)&'Slack Audit'!AA3&Char(10),""))
```
- [ ] copy and paste the following formula in cell O2, and copy it till the last row (select cell O2, hover over the small blue square or circle, grab the `+` symbol and drag it till the last row)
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
- [ ] select cell C3, select enter twice (the error should disappear)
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
- [ ] delete all rows without any meeting names except for one (SHIFT+CRTL+down arrow will select all empty rows)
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
- [ ] select the data starting from the first cell in column A till the green border of the filter, the second last cell in column H (do not cross over into Section 2 or column I)
- [ ] right click and select `Delete selected rows`
- [ ] select the funnel next to `Team` in column G
- [ ] under `Filter by values`, select `Select All` (only your project's name should appear)
- [ ] select `OK`
- [ ] undo the sheet filter by selecting the green funnel in the tool bar

#### In Section 2
_There is a formula set in this section to filter out meetings that are in any Zoom account but not on the Zoom Setup spreadsheet. As you move data around and add formulas, it is expected that the values in this section will keep changing._
#### In Section 3
- [ ] check that column B through H have been auto filled
- [ ] delete all empty rows except the last one
#### In Section 1 again
_In this step, the meeting names in column A of Section 1 will be moved around to match the sequence of meeting in column B of Section 3. It is very likely that the names will not match, so try to match the `Day of the week` and `Meeting Time Start (Pacific Time)`, etc. of meetings that sound similar._
- [ ] move the rows up or down to place a meeting in the right order (to match with column B of Section 3)
- [ ] add a row for a meeting that is not listed in column A but appears in column B of Section 3

_Next, formulas will be added. As you go through these steps, some cells may turn red. That is expected._

- [ ] add an `=` sign before the function in cell B2
- [ ] press `Enter` at the end of the formula to save
- [ ] check that the values for column I changed to `YES`
- [ ] delete all rows without data except for one

_If any `!REF` errors pop up during these steps, ignore them. They should be resolved after the last action item for this tab is complete._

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
- [ ] delete all rows without any data except for one
- [ ] check that the formula in columns K and L is copied till the last filled row in this section
#### In Section 3
- [ ] check that the formula in column K and L is copied till the last row in this section

_You are done with this tab._

### Set up the `Slack Audit` sheet
Access the `Slack Audit` tab
#### In Section 1
- [ ] check that columns B through F have been auto filled
- [ ] add channel names to column A

_For this step, we will be pasting data from the `Details` sheet into column A of the `Slack Audit` sheet repeatedly. The number of repetitions will be equal to the number of Slack channels minus one as the first channel name is already pasted in. Channel names can be found under cell B14 (`Slack Channel Names`)._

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
   - [ ] copy the next channel name from the `Details` tab and paste it into the next empty cell in column A of the `Slack Audit` sheet. As a reminder Channel names can be found under cell B14 (`Slack Channel Names`).
   - [ ] copy the same channel name into the cells below to match the number of meetings (e.g. if there are 9 meetings, the channel name should be repeated 9 times)
- [ ] paste the following formula in the first empty cell in column B and copy it till the last row with corresponding data in column A
```
=IFERROR(FILTER(B3:F3,OFFSET(A3,ROW()-ROW(A3),0)<>"",OFFSET(A3,ROW()-ROW(A3),0)<>A3),"")
```
- [ ] after all channel names have been added, delete all rows without data except for one 
   - select the row where you want to start, select SHIFT+CRTL+down arrow
   - with SHIFT+CRTL still selected, find and select the last row
   - release SHIFT
   - right click, select `Delete rows 00 - 00

_You are done with this tab._

### Close out this task
_You are done with all the steps in this task. You will now close it out in the main body of the issue._

- [ ] check the box for `Setup Automation Formulas for the Audit` in the `Admin Prep` action items of this issue
- [ ] remove `status: needs automation formulas` label
- [ ] close the tabs you just opened (wiki, spreadsheet)
- [ ] hide this comment as RESOLVED, you are finished with this step
````
