# Introduction

The functional requirements defines at a high level what the software will do based
on user interaction.

# Reference Documents

* [Firefly III](https://github.com/firefly-iii/firefly-iii)
* [Firefly III](https://api-docs.firefly-iii.org/)
* [Firefly-III-Email](https://github.com/davidschlachter/firefly-iii-email-summary)

# System Description

This program will generate reports using Firefly's API.
The program should have the ability to create reports in different formats
such as by email and csv.

# TUI

Will probably use [trogon](https://github.com/Textualize/trogon) initially.
This will enable the ability to also use with a task scheduler like cron.

# Report Formats

## Email

Should have the option to include an attachment but initially will send a html
format.
The module should be generic enough to accept email(s) to send to, subject and
body.

Also will need to load the information to be able to use a 3rd party email
service like Gmail to be able to send the email.
This will be in the config file.
Initially only Gmail will be verified to work.

## CSV/Spreadsheet

Initially on CSV will be supported.
If a report has more than on table, then each table will be saved in a separate
file.
Spreadsheet will have all the tables in one file.
The module should be generic enough to accept a list of tables and some basic
options for formatting (mainly for spreadsheets).

## PDF/Markdown

Will not be supported initially.
Markdown will be supported first then PDF though both formats will be treated
similarly.
The module should be generic enough to basically accept the input format and be
able to output to file.
There may be some formatting like page size for PDFs but will stay basic.

# Firefly III API

Initially will support v1 of the API.
There should be a module that will communicate with the API and put the JSON
data into a table using something like Pandas or Polars.
The report will determine which API is called but a single module will be used.
For now, only data retrieval will be supported -- will not support altering
data on Firefly itself.

## V1 Categories

This is to get a list of all the categories (`/api/v1/categories`).

## V1 Category Summary

This is to get the sum of a particular category for a particular date range
(`/api/v1/categories/{id}?start={date}&end={date}`)

## V1 Summary

This is to get basic sums of data like net worth, spend and earned amounts
(`/api/v1/summary/basic?start={date}&end={date}`).

## V2 Budgets

List all the budgets (`/api/v2/budgets`).

## V2 Budgeted

Returns the budgeted amount for a given budget in the given period (`/api/v2/budgets/{id}/budgeted?start={date}&end={date}`).

## V2 Budget Spent

Returns the spend amount for the given budget in the given period
(`/api/v2/budgets/{id}/spent?start={date}&end={date}`).

# Reports

Generally speaking reports will return the same data no matter the output
format.
Some difference could be for spreadsheets, additional tables may be provided
like transactions.
Most of the data will be in table format.

## Income/Expenses Report

This will accept start and end dates so that it can be used for example weekly
and monthly reports.

This report will show expenses by category and the total for each category.
Optionally include columns to show the month/quarter/year spend (based on the
end date).

For certain report formats like email, there should be an option to include an
additional summary table.
This summary table should show (based on end date):

* Total spent month/quarter/year.
* Total earned month/quarter/year.
* Difference.
* Current net worth.

This will use following APIs:

* Categories
* Category Summary
* Summary

These will get called multiple times for different time periods.
For example, a monthly report should include data for that month and at least
data year to date.
Instead of the report determining what to include based on if it is a monthly
or weekly report, there should be options to include different intervals of
dates.

## Budget Report

This will accept start and end dates similar to the Income/Expenses report.

This report will show expenses by budget and what the budget is for the start
and end date range.
There should be an additional column to show the difference.
Finally there should be a column to show what the budgeted amount is and the
auto budget period (ex. monthly, yearly, etc.).

For certain report formats like email, there should be an option to include an
additional summary table.

* Total budget month/quarter/year.
* Total spent by budget month/quarter/year.
* Difference.
* Amount of items that are not budgeted and not bills.

## Bills Report

This report will accept start and end dates as well.
During those dates will show how much was spent for each bill.
If there are any bills that are coming up within the start and end dates (not
in the past) and 2 weeks past the end date, will get flagged and highlight the
expected due date (expected match in Firefly).

## Direct Database Access

**Note** that this will not be initially supported.
Depending on the use of the API it may not be required.
This is optionally to be able to directly connect to the database.
Initially PostgreSQL will be supported though SQLite maybe supported.
This is to be able to create reports with data that may not be exposed by the
API.
Will make use of a library like
[aiosql](https://github.com/nackjicholson/aiosql) and will either need to keep
to the SQL standard so that I can support PostgreSQL and SQLite or most likely
keep the queries separate

# Constraint Requirements

The will initially support Ubuntu 22.04 x86 hardware with the goal to support
other hardware and software.
The program will be a Python package with the ability to work with
[pipx](https://pypa.github.io/pipx/).

