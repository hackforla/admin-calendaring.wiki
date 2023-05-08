## Types of errors with descriptions and how to resolve them
_Hovering over the error will open a pop-up with the error description._
- Type: #REF! with the description `You need to connect these spreadsheets. The first time the destination spreadsheet pulls data from a new source spreadsheet, permission is needed to be granted.
 Learn more  Allow access`
  - Solution: select the green `Allow access` button

- Type: #REF! with the description `Error Array result was not expanded because it would overwrite data in [cell number].`
  - Solution: this error should resolve automatically once the data has been filtered for the related project/CoP

- Type: #N/A with the description `Error No matches are found in FILTER evaluation.`
  - Solution: this error should resolve automatically once the project or CoP names are filled in the `Details` tab

- Type: #N/A with the description `Error Import Internal Error.`
  - Solution: this error should resolve automatically when the URL of the document is properly copied and pasted into the cell being referenced in the `IMPORTRANGE` formula

- Type: While using the menu option `Get Data > Get Recurring Events`, `Exception: Request failed for https://www.vrms.io returned code 503. Truncated server response: Details Dismiss`
  - Solution: select `Dismiss` and retry after 5 minutes

### For errors with no solution listed here or if they are unresolved after trying the solution
- Follow [these instructions](https://github.com/hackforla/admin-calendaring/wiki/Reach-the-Admin-Team) to reach the Admin team for help