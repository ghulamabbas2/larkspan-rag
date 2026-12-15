# Importing data

You can import tasks from a CSV or Excel file under Project settings > Import.

## Size limits and ERR-5007

One import file can be up to 50 MB and up to 100,000 rows. A bigger file is refused with ERR-5007: import file is too large. Split it into several files and import them one after the other.

## Dates in the wrong format

The importer reads dates as month/day/year (MM/DD/YYYY) unless you choose another format. If your file uses day/month/year, choose DD/MM/YYYY in the "Date format" setting before you start the import. If dates already came in wrong, delete the imported tasks and import again with the right setting.

## Custom fields

Columns can fill custom fields. Each value must fit the field's type, or the row is skipped with ERR-4220. See "Custom fields".
