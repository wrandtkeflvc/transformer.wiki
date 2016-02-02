# TODO

## Stuff that needs to be looked at
* Ruby gem 'roo' has an api for reading excel spreadsheets.  Will need to investigate.
* Improve node building heuristics.
  * Order of columns is critical for a few of the columns.
    * Notably for `name personal date`
* Check input size on mods associations and report problems to user.
* Need to develop test harness.
* Separate out opening the Excel, transforming to MODS, and validation.  As of Jan. 2016, at least one child element of originInfo is required at the validation step.  This is because the transformer creates an empty originInfo element if the spreadsheet has no info for child elements.  A workflow with programmatically opening the spreadsheet, then transforming XML, then validating against MODS would bring requirements closer into conformance with the schema.  Additionally, if the transformation step used XSLT, then mappings could be explored and altered by someone unfamiliar with Ruby.

## Ongoing
* Add more tag definitions as needed.


