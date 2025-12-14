# Introduction

This document is a living document.
This document will describe the initial release of this program.
Each additional release will either update this document or have a separate
document for that release.

# Version History

| Date       | Version | Author            | Description      |
| ---------- | ------- | ----------------- | ---------------- | 
| 2024-08-09 | 0.1.0   | Christopher Tyler | Initial release. |

# Reference Documents

- [Firefly III](https://github.com/firefly-iii)
- [Firefly III](https://api-docs.firefly-iii.org)
- [Firefly-III-Email](https://github.com/davidschlachter/firefly-iii-email-summary)

# Project Overview

This program will generate reports using Firefly's API.

# Proposed Solution

For the initial release, will only support Category report.
This report will be a single table with the total for each category.
The output of this report will be either csv or email.
The main goal of this release is to have the framework setup to be able to extend
reports and extend outputs.

For example, there should be a way to create a report by including different
tables, however a report will not be hard-coded for those tables.
The report itself will merely be a list of tables to include.

Will make use of Firefly APIs to get the data.

# Alternate Solutions

## Modify Firefly-III-Email

Current code is one big main function.
Instead, will create a function to do the API and functions to create either an
email or csv file.
The biggest issue is that the existing code is not really written to be separated
easily.
The upside would be that it would be quick to create reports but would be more
trouble than it is worth to create an expandable code structure.

# Implementation

Will split the implementation between configuration, API, reports, output
formats and tests.

## Configuration

Initial release will create a configuration file (toml) if one doesn't exists.
The configuration initially will have:

- Email settings.
- Firefly URL.
- Firefly access token.

The default location for the settings on Linux-based systems will be
`~/.config/firefly_reports/settings.toml`.
Eventually will include an option within the program to edit/input each of the
settings.
Also eventually there will an option to denote where the settings file is
located.

## API

Initially only `/api/v1/categories/` will be supported.
Will use that call to get a list of the categories and then use
`/api/v1/categories/{id}?start={date}&end={date}` to get the total for that
particular category.
API class will make it easy to expand the different API calls with a base class
to handle requesting the data from Firefly.
Then for example for categories, will have a method to return a list of
categories, total of a particular category and the last method to return a table
of all the categories.
