**NACO Stats**

Python script runs each weekday morning as a cronjob
 
**OnlineSave Google Sheet**

Data from the text files (created by the macro) is being uploaded to `OnlineSave`, which should be edited only by NACO committee members. A filtered copy of this data is pulled into separate Google Sheet for the MELT team using the `IMPORTRANGE` function. This prevents errors in the main sheet and should allow editing, filtering, conditional formatting, etc. in the copy.
* OnlineSave has one tab per calendar year
* `OnlineSave_MELT` function (put into the first cell of a blank sheet): `=FILTER(IMPORTRANGE("https://docs.google.com/spreadsheets/d/{sheet id goes here without curly brackets}","2019!A:H"),MATCH(INDEX(IMPORTRANGE("https://docs.google.com/spreadsheets/d/{sheet id goes here without curly brackets}","2019!A:H"),0,2),melt!A:A,0))`
* make sure that the `melt` tab has the updated list of melt team members

`OnlineSave` color codes (conditional formatting):
  * gray = done
  * yellow = duplicate
  * blue text = record to review as a group
  * orange = yw
  * green = lw
  * red = jwb
  * purple = ls
  * blue = rh
 
When headings have been produced, they are either marked as `DONE` or `ok`

**Totals**
* New NARs are counted from `OTHER` + `ADD`
* Updated NARs are counted from `OTHER` + `RPL`
* New SARs are counted from `SERIES` + `ADD`
* Updated SARs are counted from `SERIES` + `RPL`
* BIBCO original and member comes from 902s of bib records (`902$g` = `p`)
* SACO numbers from separate, dedicated Google Sheet