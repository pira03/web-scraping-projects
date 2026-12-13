# Web Scraping Projects

Python projects that collect structured data from e-commerce and rental websites, using `requests`, `BeautifulSoup` and `pandas`.

| Project | What it does | Output |
|---|---|---|
| [Flipkart Power Banks](flipkart-power-banks/) | Goes through 10 category pages and scrapes the name, price and rating of each product | [`flipkart.csv`](flipkart-power-banks/flipkart.csv), 400 products |
| [Airbnb Markham](airbnb-markham/) | Collects listing URLs from search results, then scrapes each listing's name, nightly price (CAD) and description | pandas DataFrame |

## Skills shown
- Handling pagination by following "next page" links
- Two-stage scraping: collect links first, then scrape each detail page
- Parsing HTML with CSS class selectors
- Cleaning data: converting price strings to floats, handling missing ratings
- Saving structured output with pandas

## Tech stack
Python · requests · BeautifulSoup · pandas · Jupyter

## Run
```bash
pip install requests beautifulsoup4 lxml pandas jupyter
jupyter notebook
```

> **Note:** websites change their HTML often, so the CSS class selectors in these notebooks may need updating. These projects are for learning only; always check a site's terms of service and `robots.txt` before scraping it.
