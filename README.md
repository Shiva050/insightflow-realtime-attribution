# InsightFlow

[![tests](https://github.com/Shiva050/insightflow-realtime-attribution/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/Shiva050/insightflow-realtime-attribution/actions/workflows/tests.yml)

A sales team has leads in a CRM, bookings in Calendly, ad spend in daily files and video views in Wistia. InsightFlow brings them together on AWS to answer two questions: who should follow up on this new lead, and which channels bring in bookings?

I built this as a personal project and deployed it to AWS in July 2026. The spend and video feeds used real source data. The CRM and booking feeds have only been run with synthetic events, sent through the same endpoints a real webhook would use.

![InsightFlow system context](assets/architecture-overview.svg)

## How it works

Everything lands in S3 as raw JSON first. From there it takes two paths.

**Lead alerts.** A new lead waits ten minutes in SQS so the CRM has time to assign an owner, then a Lambda sends the alert. If there's still no owner, the alert goes out anyway and an hourly job keeps checking.

![CRM alert path](assets/architecture-crm-realtime.svg)

**Reporting.** Athena rebuilds 10 cleaned tables and 8 metric tables as Parquet. Each build writes new tables and then switches the views over, so nobody reads a half-finished build. A Streamlit dashboard reads the metric tables.

| Source | How it arrives | What makes a rerun safe |
|---|---|---|
| Close CRM | Webhook | File named by event ID, so a repeat overwrites itself |
| Calendly bookings | Webhook | File named by invitee |
| Ad spend | Daily files | Content hash, checked against a manifest |
| Wistia | Scheduled API pull | Each day is requested again as a whole |

## Decisions worth explaining

**A duplicate alert is better than a missed lead.** The alert is sent before it's recorded as sent. If the function dies between the two, the lead is alerted twice. The other order would lose it silently.

**Claiming an event is one conditional write.** Checking DynamoDB and then writing leaves a gap where two copies of the same event both get through.

**Spend files overlap.** Each file covers 30 days, not one, so adding them up counts the same spend up to 30 times. Across 30 files, 2,700 rows came down to 177 once the overlap was removed.

**No cursor on Wistia.** Its API returns newest records first. Saving a cursor partway through a failed run would hide the older records for good.

**No partitions on the cleaned tables.** Athena can write at most 100 partitions in one `CREATE TABLE AS` query. Daily partitions on a full rebuild would work for about three months and then fail.

**"Not measurable" is different from zero.** None of the video sessions had an email attached, so views can't be linked to leads. The dashboard says that instead of showing 0%.

[SOURCE_CONTRACTS.md](SOURCE_CONTRACTS.md) covers how each source really behaves, including where it differs from its documentation.

## Tests

```bash
pip install boto3
python3 tools/run_tests.py
```

The suite has 272 checks and needs no AWS account. GitHub Actions runs it on every push to `main` and `dev`, and a deploy only starts if it passes. Athena can't run locally, so the SQL gets structural checks there and was run against real Athena separately.

To send the same event five times at once against your own deployment, and confirm you get one file and one alert:

```bash
python3 tools/replay.py --url https://YOUR_API/deploy/crm --repeat 5 --concurrent
```

The webhooks reject unsigned requests by default. The replay tool does not sign its events, so set `REQUIRE_SIGNATURE=false` on a test deployment first, and take it off afterwards.

## Known gaps

- The Close and Calendly webhooks haven't been connected to live accounts.
- Slack isn't connected yet. Alerts are written to CloudWatch instead of being posted.
- I haven't published latency or cost figures.
- Infrastructure is documented in [infra/console-setup.md](infra/console-setup.md) but not written as code.
- The ingest role still uses `AmazonS3FullAccess` and should be narrowed.

## Layout

```
lambdas/    8 functions, one per folder
sql/        bronze, silver and gold table builds
streamlit/  dashboard
tests/      offline test suites
tools/      test runner, event replay, diagram generators
infra/      what is deployed, and why
```

I used Claude Code as a coding assistant on this project, which is why it appears as a co-author in the commit history.
