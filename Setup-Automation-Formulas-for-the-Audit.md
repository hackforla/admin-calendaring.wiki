# Setup Automation Formulas for the Audit
Copy the following block of instructions into a new comment on your issue and follow them.

````
- [ ] open resource 2.0 in a new window
- [ ] view side by side with the issue window
#### Setup the Overall Audit Sheet
- [ ] access the `Overall Audit` sheet and do the following:
   - [ ] change the header color to `#38761d` (the second to last green in the `Fill color` option)
   - [ ] change the header font color to white
   - [ ] change the header name in Col C to `Name of Meeting in Zoom Setup Spreadsheet`
   - [ ] hide columns D, N, O, V and U
   - [ ] insert a column at the end and name the header `Auto Notes`
   - [ ] insert 3 more columns at the end (do not name them)
   - [ ] in the column named `Auto Notes`, copy and paste the following formula
```
IF(AND(C2='hackforla.org-VRMS'!A3,C2='Calendar Event Audit'!A2,C2='Zoom Accounts Audit'!B2,C2='Slack Audit'!B3),'hackforla.org-VRMS'!K3&Char(10)&'Calendar Event Audit'!S2&Char(10)&'Zoom Accounts Audit'!K2&Char(10)&'Zoom Accounts Audit'!K17&Char(10)&'Slack Audit'!Y3&Char(10)&'Slack Audit'!Y7&Char(10)&'Slack Audit'!Y11&Char(10)&'Slack Audit'!Y15)

```
#### Setup the Calendar Event Audit Sheet
   - [ ] copy the sheet URL starting from `https` till the `/` before `edit`
   - [ ] there are 3 `query` functions on this sheet (2 in column A and 1 in column R), do the following for each:
      - [ ] replace `[Replace URL]` with the URL you just copied
      - [ ] add an `=` sign before both the function
      - [ ] click anywhere outside the cell to save the updates
      - [ ] check that the values for column R changed to `YES`
      - [ ] adjust the number of rows in each section as needed once populated with the data
   - [ ] in cell S2, add an `=` sign before both the function then click anywhere outside the cell to save the update
   - [ ] copy the formula down till all the cells with data are covered
#### Setup the hackforla.org-VRMS Sheet
- [ ] next, access the `hackforla.org-VRMS` sheet and do the following:
   - [ ] copy the sheet URL starting from `https` till the `/` before `edit`
   - [ ] there are 2 `query` functions on this sheet (2 in column A and 1 in column R), do the following for each:
      - [ ] replace `[Replace URL]` with the URL you just copied
      - [ ] add an `=` sign before both the function
      - [ ] click anywhere outside the cell to save the updates
      - [ ] check that the values for column J changed to `YES`
      - [ ] adjust the number of rows in each section as needed once populated with the data
      **Note:** the formula in column K is already setup
#### Setup the Zoom Accounts Audit Sheet
- [ ] 





````