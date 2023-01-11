# Setup Automation Formulas for the Audit
Copy the following block of instructions into a new comment on your issue and follow them.

````
- [ ] open resource 2.0 in a new window
- [ ] view side by side with the issue window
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
- [ ] next, access the `Calendar Event Audit` sheet and do the following:
   - [ ] 



````