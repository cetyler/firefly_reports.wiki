# Introduction

[Firefly](https://www.firefly-iii.org) is a free and open source personal
finance manager.
Firefly Reports adds the ability to get email reports to help keep track of
your spending.

# Version History

| Date       | Version | Author            | Description                     |
| ---------- | ------- | ----------------- | ------------------------------- |
| 2025-12-13 | 0.4.0   | Christopher Tyler | Initial release.                |

# Installation

Firefly Reports require Python being installed.
Firefly Reports is tested to work with Python 3.12, 3.13 and 3.14.
While I have only tested using Linux specifically Ubuntu 24.04 Firefly Reports
should work on other operating systems.

## Recommended Method

I recommend to [uv](https://docs.astral.sh/uv/) to install Python and Firefly
Reports.

```bash
$ uv tool install firefly_reports
```

Installing as a tool will allow Firefly Reports to be used as an executible
program.

## Alternate Methods

To install, you can use [pipx](https://pipx.pypa.io/latest/):

```bash
$ pipx install firefly_reports
```

If using `pip`, I would suggest using a virtual environment.

## Post Installation Setup

After installing, you can use `--help` to get the inputs:

```bash
Usage: firefly_reports [OPTIONS] CONFIG_FILE

Options:
  --start_date [%Y-%m-%d]
  --end_date [%Y-%m-%d]
  --help                   Show this message and exit.
```

By default the start date will be a week from when the program is run and the
end date will be the day of the program is run.

Copy [example_config.toml](https://github.com/cetyler/firefly_reports/blob/main/example_config.toml)
to your PC and update the following:

```toml
[email]
server = "smtp.gmail.com"
port = 587
starttls = true         # Use STARTTLS
authentication = true   # Login with username and password
user = "your_email_address@gmail.com"
password = "password"
from = "your_email_address@gmail.com"
to = ["email1@example.com","email2@example.com"]

[firefly]
url = "http://firefly_instance:8085"
access_token = "your_api_access_token_key"
```

I verified that using [Gmail](https://gmail.com) works but haven't checked other email
providers.
Look at [Firefly's documentation](https://docs.firefly-iii.org/how-to/firefly-iii/features/api/)
to get your access token.
As you can see, Firefly Reports doesn't need to be on the same system as Firefly.

# How to Use

Currently only one report is supported.
This report will include the following:

- Budget.
- Categories (income and expenses).
- Total amount spent between the start and end dates.
- Total amount earned between the start and end dates.
- Total amount spent so far for the calendar year.
- Total amount earned so far for the calendar year.

## Budget

Each budget item will take the total amount spent between the start and end
dates.
The amount left in the budget is based on the frequency.
For example if the report is a weekly report and during the week spent $100 for
groceries.
The groceries budget for $400 per month.
The remaining would be $300.
The budget period in the case would be monthly.

## Category

Each category will take the total amount spent/earned between the start and end
dates.
There are some categories that will have both spent and earned which both will
show as well as the total amount.

## Year to Date Summary

Will take the total amount earned, spent so for the year as well as the
difference.

# Development

## Setup

The recommended way is to use `uv`:

```bash
$ git clone git@github.com:cetyler/firefly_reports.git
$ uv venv --python 3.13
Using Python 3.13
Creating virtualenv at: .venv
Activate with: source .venv/bin/activate
$ source .venv/bin/activate
$ uv sync --dev
```

You can use `pip` as `requirements.txt` is provided.

## Testing/Linting

I make use of [GitHub Actions](https://docs.github.com/en/actions) but I do
make use of [pre-commit](https://pre-commit.com) as well.
[pytest](https://docs.pytest.org/en/stable/) for running tests.

## Configuration

The config file is formatted as [toml](https://toml.io/en/).
There are two sections in the config file.
As the features get added the intent is to add to the config file and not modify
any existing ones.

### Email

Each option should be straight-forward to understand.
One highlight is `to` where it accepts a list of email addresses though one
address can be entered.

### Firefly

The `url` should be the web address of your Firefly instance.
The `access_token` is your API access key.

## Design

The design makes use of Python's standard library.
The following dependencies are used:

- BeatifulSoup
- Click
- Requests

For development work the following additional are required:

- Coverage
- pre-commit
- pytest (with some plugins)
- ruff

### Email

There is one Email class.
There is currently not retry if there are any issues while attempting to send
the email.
This class takes the following inputs:

- email_to: str
- email_from: str
- subject: str
- body: str
- smtp_server: str
- smtp_port: int
- smtp_starttls: bool
- smtp_user: str
- smtp_password: str
- smtp_authentication: bool

This class only have `send_email()` method.

### Firefly

There is one Firefly class and EmailReport class that references Firefly class.

The Firefly class is what interacts with the Firefly APIs.
There is no retry when making API calls.
This class takes the following inputs:

- url: str
- access_token: str

The intent of this class is not to call directly but call EmailReport instead.
This class have the following methods:

- get_about()
  - Information about the Firefly instance.
- get_budgets(start_date, end_date)
  - Returns budget data.
- budget_report(start_date, end_date)
  - Returns Dict for each budget item with spent, remaining and budget period.
  - Calls get_budgets() for the data.
- get_categories(start_date, end_date)
  - Returns category data.
- category_report(start_date, end_date)
  - Returns Dict for each category with spent, earned and total.
  - Calls get_category_data()
- summary_report()
  - Returns Dict with summary of earned, spent and difference year to date.

This class will get expanded over time for the various API calls that Firefly
supports.

The EmailReport class inherits Firefly class.
This class takes the following additional inputs:

- start_date: date
- end_date: date

This class have the following methods:

- get_ordinal_suffix(day)
  - This is just to help with formatting (ex. 1st, 2nd, etc.).
- format_date_with_ordinal(date)
  - Returns formatted date.
  - Uses get_ordinal_suffix().
- create_report()
  - Return report in HTML.
  - This takes get_about(), budget_report(), category_report and summary_report().
  - The HTML is done manually.

If multiple reports will get supported in the future this will require a breaking
change.
