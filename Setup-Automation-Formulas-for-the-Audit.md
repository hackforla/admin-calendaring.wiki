# Setup Automation Formulas for the Audit
Copy the following block of instructions into a new comment on your issue and follow them.

````
## Setup Automation Formulas
- [ ] open resource 2.0 in a new window
- [ ] view side by side with the issue window
### Setup the Overall Audit Sheet
- [ ] access the `Overall Audit` sheet and do the following:
   - [ ] change the header color to `#38761d` (the second to last green in the `Fill color` option)
   - [ ] change the header font color to white
   - [ ] change the header name in Col C to `Name of Meeting in Zoom Setup Spreadsheet`
   - [ ] hide columns D, N, O, U and V
   - [ ] insert a column at the end and name the header `Auto Notes`
   - [ ] in the column named `Auto Notes`, copy and paste the following formula
```
IF(AND(C2='hackforla.org-VRMS'!A3,C2='Calendar Event Audit'!A2,C2='Zoom Accounts Audit'!B2,C2='Slack Audit'!B3),'hackforla.org-VRMS'!K3&Char(10)&'Calendar Event Audit'!S2&Char(10)&'Zoom Accounts Audit'!K2&Char(10)&'Zoom Accounts Audit'!K17&Char(10)&'Slack Audit'!Y3&Char(10)&'Slack Audit'!Y7&Char(10)&'Slack Audit'!Y11&Char(10)&'Slack Audit'!Y15)
```
   - [ ] insert 3 more columns at the end (do not name them)
**NOTE:** there will be more formulas to add once all the other sheets have been setup
### Setup the Calendar Event Audit Sheet
**NOTE:** This sheet is divided into 3 sections indicated by the colored rows
- [ ] copy the sheet URL starting from `https` till the `/` before `edit`
- [ ] there are 3 `query` functions on this sheet (2 in column A and 1 in column R), do the following for each:
   - [ ] replace `[Replace URL]` with the URL you just copied
   - [ ] add an `=` sign before both the function
   - [ ] press `Enter` at the end of the formula to save
   - [ ] check that the values for column R changed to `YES`
- [ ] in cell S2, add an `=` sign the function then press `Enter` at the end of the formula to save
- [ ] copy the formula down till all the cells with data are covered
- [ ] adjust the number of rows in each section as needed once populated with the data
### Setup the hackforla.org-VRMS Sheet
**NOTE:** This sheet is divided into 3 sections indicated by the colored rows
- [ ] next, access the `hackforla.org-VRMS` sheet and do the following:
   - [ ] copy the sheet URL starting from `https` till the `/` before `edit`
   - [ ] there are 2 `query` functions on this sheet (cell C2 and J2), do the following for each:
      - [ ] replace `[Replace URL]` with the URL you just copied
      - [ ] add an `=` sign before the function
      - [ ] press `Enter` at the end of the formula to save
      - [ ] check that the values for column J changed to `YES`
      - [ ] adjust the number of rows in each section as needed once populated with the data
      **NOTE:** the formula in column K is already setup
### Setup the Zoom Accounts Audit Sheet
**NOTE:** This sheet is divided into 3 sections indicated by the colored rows
- [ ] remove irrelevant (other projects') data
   - [ ] select the green funnel next to `Team` in column G
   - [ ] under `Filter by values`, select `Select All`
   - [ ] unselect your project name so that the checkmark next to it disappears
   - [ ] select `OK`
   - [ ] select the data starting from A2 till column H and the last row above row 53 (till the green border of the filter)
   - [ ] right click and select `Delete selected rows`
   - [ ] select the green funnel next to `Team` in column G
   - [ ] under `Filter by values`, select `Select All` (only your project's name should appear)
   - [ ] select `OK`
   - [ ] undo the sheet filter by selecting the green funnel in the tool bar
- [ ] pull data from Zoom Setup Spreadsheet
   - [ ] for the `query` function in column B for the section tilted `Data Pulled from Zoom Setup Spreadsheet`, do the following:
      - [ ] copy the sheet URL starting from `https` till the `/` before `edit`
      - [ ] replace `[Replace URL]` with the URL you just copied
      - [ ] add an `=` sign before the `query` function
      - [ ] press `Enter` at the end of the formula to save
- [ ] adjust meeting names to match
   - [ ] in the main section, adjust the rows under column A (Name of Meeting in Zoom Account) to match the sequence of meetings under column B (Name of Meeting in Zoom Setup Spreadsheet) under the `Data Pulled from Zoom Setup Spreadsheet` section
   - [ ] if there is a meeting that is not listed in column A, add a missing row in it's place
- [ ] there are 2 more `query` functions on this sheet (cell B1 and I1), do the following for each:
   - [ ] replace `[Replace URL]` with the URL you just copied
   - [ ] add an `=` sign before both the function
   - [ ] press `Enter` at the end of the formula to save
   - [ ] check that the values for column I changed to `YES`
- [ ] adjust the number of rows in each section as needed once populated with the data
### Setup the Slack Audit sheet
**NOTE:** This sheet is divided into 2 sections indicated by the colored rows
- [ ] there is 1 `query` function on this sheet (cell B2), do the following:
   - [ ] replace `[Replace URL]` with the URL you just copied
   - [ ] add an `=` sign before both the function
   - [ ] press `Enter` at the end of the formula to save
**NOTE:** We are working with a hypothetical number of channels for now that will be updated to reflect the actual number during the Slack audit process
- [ ] adjust the number of rows in each channel to match the number of meetings
### Add Remaining Formulas to Overall Audit Sheet
- [ ] access the `Overall Audit` tab
- [ ] in column F,
   - [ ] add an `=` sign
   - [ ] access the `Zoom Accounts Audit` tab
   - [ ] select the first cell in column I under the `Data Pulled from Zoom Setup Spreadsheet` section
   - [ ] press `Enter` to save
   - [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
- [ ] in column G,
   - [ ] add an `=` sign
   - [ ] access the `Zoom Accounts Audit` tab
   - [ ] select cell A2
   - [ ] press `Enter` to save
   - [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
- [ ] in column H,
   - [ ] add an `=` sign
   - [ ] access the `Calendar Events Audit` tab
   - [ ] select the first cell in column J under the `Data Pulled from Zoom Setup Spreadsheet` section
   - [ ] press `Enter` to save
   - [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
- [ ] in column I,
   - [ ] add an `=` sign
   - [ ] access the `Calendar Events Audit` tab
   - [ ] select cell B2
   - [ ] press `Enter` to save
   - [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
- [ ] in column J,
   - [ ] add an `=` sign
   - [ ] press `Enter` to save
   - [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
- [ ] in column K,
   - [ ] add an `=` sign
   - [ ] press `Enter` to save
   - [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
- [ ] in column L,
   - [ ] add an `=` sign
   - [ ] access the `hackforla.org-VRMS` tab
   - [ ] select cell D3
   - [ ] press `Enter` to save
   - [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
- [ ] in column M,
   - [ ] add an `=` sign
   - [ ] access the `hackforla.org-VRMS` tab
   - [ ] select cell E3
   - [ ] press `Enter` to save
   - [ ] copy the formula down to the last row by dragging the tiny blue box at the end of the cell all the way down
- [ ] check the box for Setup Automation Formulas for the Audit in the Action items of this issue
- [ ] close the tabs you just opened (wiki, spreadsheet)
- [ ] hide this comment as RESOLVED, you are finished with this step
````
