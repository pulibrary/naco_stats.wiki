**NACO Stats**

Python script runs each weekday morning as a cronjob
 
OnlineSave Google Sheet's color codes:
  * gray = done
  * yellow = duplicate
  * blue text = record to review as a group
  * orange = yw
  * green = lw; red = jwb
  * purple = ls
  * blue = rh
 
When headings have been produced, they are either marked as `DONE` or `ok`

**OnlineSave Google Sheet**

Data from the text files (created by the macro) is being uploaded to OnlineSave, which should remain read-only. Working copies of this data are pulled into separate Google Sheets using the `IMPORTRANGE` function. This prevents errors in the main sheet and should allow editing, filtering, conditional formatting, etc. in the copies.
* OnlineSave has one tab per calendar year
* `OnlineSave_MELT` function (put into the first cell of a blank sheet): `=FILTER(IMPORTRANGE("https://docs.google.com/spreadsheets/d/{sheet id goes here without curly brackets}","2019!A:H"),MATCH(INDEX(IMPORTRANGE("https://docs.google.com/spreadsheets/d/{sheet id goes here without curly brackets}","2019!A:H"),0,2),melt!A:A,0))`
* `OnlineSave_for_editing` formula: `=IMPORTRANGE("https://docs.google.com/spreadsheets/d/1VwMLPc2mgLyE7xIxX73-lqkQHOsVrjDbAsHPkDvtLts","2019!A:H")`


