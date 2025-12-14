# Introduction

The user requirements defines at a high level what the software will do based
on user interaction.

# Version History

| Date       | Version | Author            | Description                     |
| ---------- | ------- | ----------------- | ------------------------------- |
| 2023-07-02 | 0.1.0   | Christopher Tyler | Initial release.                |
| 2024-08-09 | 0.2.0   | Christopher Tyler | Remove direct database support. | 

# Reference Documents

- [Firefly III](https://github.com/firefly-iii/firefly-iii)
- [Firefly III](https://api-docs.firefly-iii.org/)
- [Firefly-III-Email](https://github.com/davidschlachter/firefly-iii-email-summary)

# System Description

This program will generate reports using Firefly's API.
The program should have the ability to create reports in different formats
such as by email and CSV.

# Intended Use

This program should have the ability to run with a scheduler such as cron.
The program should also have the ability to run using a GUI/TUI to view/save
various reports.

## Report Formats

Initially email reports should be supported.
Later on other formats such as CSV, PDF, etc. should be supported.

## Firefly III API

Will support v1 of the API.
Initially report types will be hard-coded with the goal to create a custom
report.
Eventually v2 of the API will be supported.

### Income/Expenses Report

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

### Budget Report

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

### Bills Report

This report will accept start and end dates as well.
During those dates will show how much was spent for each bill.
If there are any bills that are coming up within the start and end dates (not
in the past) and 2 weeks past the end date, will get flagged and highlight the
expected due date (expected match in Firefly).

# Constraint Requirements

This will initially support Ubuntu 22.04 x86 hardware with the goal to support
other hardware and software.
The program will be a Python package with the ability to work with
[pipx](https://pypa.github.io/pipx/).

# Operator Skill Level

The program will require knowledge of task schedulers and the ability to use
Python.
The GUI/TUI, the operator should be able to use a computer.
Modifying the config files will require some knowledge of Python initially with
the goal that the program will be able to generate and edit the config instead.
