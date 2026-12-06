# Education Nonprofits in Texas (2026 Sample)

Zero dependency MIT Python CLI and 50 row zero PII open sample extracted from the live SpecStream dataset (11,692 verified records as of December 2026). Every row includes a verifiable public source URL with zero personal emails or phone numbers.

Download the full 11,692 row CSV and Excel dataset on SpecStream:

* Full verified dataset: [https://specstream.ai/data/nonprofit-lists/education-nonprofits-in-texas](https://specstream.ai/data/nonprofit-lists/education-nonprofits-in-texas)
* Ready CSV dataset catalog: [https://specstream.ai/data/lists](https://specstream.ai/data/lists)
* Live API and MCP documentation: [https://specstream.ai/docs/api](https://specstream.ai/docs/api)

## Usage

```bash
git clone https://github.com/Specstreamai/education-nonprofits-texas-2026-cli.git
cd education-nonprofits-texas-2026-cli
python3 cli.py --limit 10
python3 cli.py --search "a" --json
python3 cli.py --live
```

## Schema

| Column | Description |
|---|---|
| `Organization Name` | Verified field from the live SpecStream nonprofit lists dataset |
| `EIN` | Verified field from the live SpecStream nonprofit lists dataset |
| `Exempt Status` | Verified field from the live SpecStream nonprofit lists dataset |
| `NTEE Cause` | Verified field from the live SpecStream nonprofit lists dataset |
| `Foundation Type` | Verified field from the live SpecStream nonprofit lists dataset |
| `Asset Class` | Verified field from the live SpecStream nonprofit lists dataset |
| `City` | Verified field from the live SpecStream nonprofit lists dataset |
| `State` | Verified field from the live SpecStream nonprofit lists dataset |
| `Tax Exempt Since` | Verified field from the live SpecStream nonprofit lists dataset |
| `Source` | Verified field from the live SpecStream nonprofit lists dataset |

## Coverage

* Sample rows included: 50
* Total verified rows in full dataset: 11,692
* Sample license: MIT (code) and CC BY 4.0 (sample data, attribution to SpecStream at https://specstream.ai/data/nonprofit-lists/education-nonprofits-in-texas)
