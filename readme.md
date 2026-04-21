# real-estate-listing-scraper

A no-nonsense Python scraper that pulls property listings from public sources 
and converts them into clean JSON or CSV. Built for analysts, agents, and 
proptech developers who are tired of copying data by hand.

## What it does

- Scrapes public property listing data
- Outputs structured JSON and CSV files
- Filters by location, price range, and property type
- Runs on a schedule or on-demand

## Who it's for

- Real estate analysts building market reports
- Developers prototyping proptech tools
- Researchers working with housing data

## Getting started

### Requirements

- Python 3.8+
- pip

### Install

git clone https://github.com/hafsaansarii/real-estate-listing-scraper
cd real-estate-listing-scraper
pip install -r requirements.txt

### Run

python scraper.py --location "Dubai" --format csv

Output lands in the /output folder.

## Configuration

Edit config.json to set your target location, filters, and output format.

{
  "location": "Dubai",
  "price_min": 500000,
  "price_max": 5000000,
  "output_format": "csv"
}

## Output sample

| Title              | Price     | Location     | Bedrooms | Type       |
|--------------------|-----------|--------------|----------|------------|
| Marina View Apt    | AED 1.2M  | Dubai Marina | 2        | Apartment  |
| JVC Studio         | AED 420K  | JVC          | Studio   | Apartment  |

## Contributing

Pull requests are welcome. Open an issue first if you're planning something big.

## License

MIT
