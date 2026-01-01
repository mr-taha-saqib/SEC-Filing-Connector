# SEC Filing Connector

A Python module for fetching and filtering SEC EDGAR filings with a clean, type-safe API.

## Features

- **Company Lookup**: Find companies by ticker symbol with automatic CIK resolution
- **Advanced Filtering**: Filter filings by form type, date range, and more
- **Download Capability**: Download filing documents directly from SEC EDGAR
- **Type Safety**: Built with Pydantic for robust data validation
- **CLI Tool**: Command-line interface for quick queries
- **Well Tested**: Comprehensive test suite with 35 passing tests

---

## Installation

```bash
pip install -e .
```

**Requirements:** Python 3.11+

**Dependencies:**
- `httpx>=0.24`
- `pydantic>=2.0`
- `pytest>=7.0`

---

## Quick Start

### Python Library Usage

```python
from sec_connector.client import SECClient
from sec_connector.models import FilingFilter
from datetime import date

# Initialize client with company data
client = SECClient(companies_data)
client.add_filings_data(filings_data)

# Look up a company
company = client.lookup_company("AAPL")
print(f"{company.name} - CIK: {company.cik}")
# Output: Apple Inc. - CIK: 0000320193

# Search filings with filters
filter = FilingFilter(
    form_types=["10-K", "10-Q"],
    date_from=date(2024, 1, 1),
    limit=5
)
filings = client.list_filings(company.cik, filter)

for filing in filings:
    print(f"{filing.form_type} - {filing.filing_date}")

# Download a filing document
filing_content = client.download_filing(
    accession_number=filings[0].accession_number,
    cik=company.cik
)
print(f"Downloaded {len(filing_content)} characters")
```

### CLI Usage

```bash
# Basic search
python -m sec_connector.cli AAPL --form 10-K --limit 5

# Filter by date range
python -m sec_connector.cli MSFT --form 10-Q --date-from 2023-01-01

# Multiple form types
python -m sec_connector.cli TSLA --form 10-K --form 10-Q --limit 10

# JSON output
python -m sec_connector.cli GOOGL --json

# Download the latest 10-K to a file
python -m sec_connector.cli AAPL --form 10-K --download aapl_10k.txt
```

**CLI Options:**
- `ticker` - Company ticker symbol (required)
- `--form` - Filter by form type (can be used multiple times)
- `--date-from` - Start date (YYYY-MM-DD)
- `--date-to` - End date (YYYY-MM-DD)
- `--limit` - Maximum results (default: 10)
- `--json` - Output as JSON instead of table
- `--download FILENAME` - Download first matching filing to file

---

## API Reference

### Models

#### `Company`
Represents a company with SEC filing information.

**Fields:**
- `ticker: str` - Stock ticker symbol
- `cik: str` - 10-digit zero-padded CIK number
- `name: str` - Company name

#### `Filing`
Represents an SEC filing.

**Fields:**
- `cik: str` - Company CIK number
- `company_name: str` - Company name
- `form_type: str` - Filing form type (10-K, 10-Q, 8-K, etc.)
- `filing_date: date` - Date of filing
- `accession_number: str` - Unique filing identifier

#### `FilingFilter`
Filter criteria for filing searches.

**Fields:**
- `form_types: list[str] | None` - List of form types to include
- `date_from: date | None` - Minimum filing date
- `date_to: date | None` - Maximum filing date
- `limit: int` - Maximum results (default: 10)

### SECClient

#### `__init__(companies_data: dict[str, dict])`
Initialize client with company ticker-to-info mapping.

#### `lookup_company(ticker: str) -> Company`
Find company by ticker symbol (case-insensitive).

**Raises:** `ValueError` if ticker not found or invalid

#### `list_filings(cik: str, filters: FilingFilter) -> list[Filing]`
Get filings for a CIK with filtering.

**Filtering:**
- Filters by form types (if provided)
- Filters by date range (if provided)
- Sorts by date descending (newest first)
- Applies limit

**Returns:** List of Filing objects

#### `download_filing(accession_number: str, cik: str) -> str`
Download a filing document from SEC EDGAR.

**Args:**
- `accession_number` - Filing accession number
- `cik` - Company CIK number

**Returns:** Filing document content as string

**Raises:** `ValueError` if download fails or inputs are invalid

---

## Testing

Run the test suite:

```bash
pytest
```

Or with verbose output:

```bash
pytest -v
```

**Test Coverage:**
- Model validation (8 tests)
- Company lookup (5 tests)
- Filing filtering (12 tests)
- Filing download (6 tests)
- Edge cases (4 tests)

All 35 tests pass successfully.

---

## Project Structure

```
sec_connector/
  pyproject.toml          # Project configuration
  README.md               # This file
  sec_connector/
    __init__.py           # Package initialization
    models.py             # Pydantic data models
    client.py             # Core SEC client
    cli.py                # Command-line interface
  tests/
    test_client.py        # Comprehensive test suite
    fixtures/
      company_tickers.json  # Sample company data
      filings_sample.json   # Sample filings data
```

---

## Development

### Running Tests
```bash
pytest tests/
```

### Type Checking
The codebase uses comprehensive type hints throughout. All public methods include proper type annotations and docstrings.

### Error Handling
- Input validation with clear error messages
- Graceful handling of missing data
- Pydantic validation for all models

---

## Examples

### Find All 10-K Filings for Apple
```python
company = client.lookup_company("AAPL")
filter = FilingFilter(form_types=["10-K"])
filings = client.list_filings(company.cik, filter)
```

### Get Recent Quarterly Reports
```python
from datetime import date, timedelta

filter = FilingFilter(
    form_types=["10-Q"],
    date_from=date.today() - timedelta(days=180),
    limit=5
)
filings = client.list_filings(company.cik, filter)
```

### Search Multiple Form Types
```python
filter = FilingFilter(
    form_types=["10-K", "10-Q", "8-K"],
    date_from=date(2024, 1, 1),
    limit=20
)
filings = client.list_filings(company.cik, filter)
```

### Download a Filing Document
```python
# Get the latest 10-K filing
company = client.lookup_company("AAPL")
filter = FilingFilter(form_types=["10-K"], limit=1)
filings = client.list_filings(company.cik, filter)

# Download the filing
if filings:
    content = client.download_filing(
        accession_number=filings[0].accession_number,
        cik=company.cik
    )

    # Save to file
    with open("filing.txt", "w") as f:
        f.write(content)
```

---

## License

This project is provided as-is for evaluation purposes.
