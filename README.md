# Teamup Sync Agent

This repo pulls events from your Teamup calendar and writes them into an Excel workbook.

## What it does

- Calls the Teamup API using your calendar key and API token
- Pulls a configurable date range of events
- Flattens the event data into tabular rows
- Writes the data to a worksheet in an Excel workbook
- Can run locally or on GitHub Actions every day

## Repo structure

```text
teamup-sync-agent/
├── .github/
│   └── workflows/
│       └── run-daily.yml
├── src/
│   └── teamup_sync_agent.py
├── .env.example
├── .gitignore
├── README.md
├── requirements.txt
└── run_local.ps1
```

## Local setup

1. Create and activate a virtual environment.
2. Install packages:

```bash
pip install -r requirements.txt
```

3. Copy `.env.example` to `.env` and fill in your real values.
4. Make sure the workbook path points to a valid location.
5. Run:

```bash
python src/teamup_sync_agent.py
```

## Environment variables

- `TEAMUP_API_KEY`: Teamup API token
- `TEAMUP_CALENDAR_KEY`: Teamup calendar key
- `WORKBOOK_PATH`: path to the Excel workbook to update
- `WORKSHEET_NAME`: target sheet name inside the workbook
- `START_OFFSET_DAYS`: offset from today for the fetch start date
- `RANGE_DAYS`: how many days ahead to pull
- `REQUEST_TIMEOUT_SECONDS`: API timeout
- `LOG_LEVEL`: logging verbosity

## GitHub Actions setup

Add these repository secrets in GitHub:

- `TEAMUP_API_KEY`
- `TEAMUP_CALENDAR_KEY`

Add these repository variables in GitHub if you want to override defaults:

- `WORKBOOK_PATH`
- `WORKSHEET_NAME`
- `START_OFFSET_DAYS`
- `RANGE_DAYS`
- `REQUEST_TIMEOUT_SECONDS`
- `LOG_LEVEL`

### Important note on Excel files in GitHub Actions

GitHub Actions runs on a cloud machine, not your OneDrive PC path. So this will only work in the cloud if:

- you keep the workbook inside the repo and commit updates back to GitHub, or
- you change the script later to write to SharePoint, OneDrive, S3, Azure Blob, etc.

Right now this repo is set up cleanly for GitHub and daily automation, but your original local path like `C:/Users/.../Rental Income.xlsx` is a local-PC path and will not exist inside GitHub Actions.

## Scheduling

The included workflow runs daily at **15:00 UTC**, which is **17:00 South Africa time** under normal SAST.

## Windows quick start

You can also run:

```powershell
./run_local.ps1
```
