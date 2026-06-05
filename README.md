# 🛒 Amazon Web Scraping with Python

A portfolio project demonstrating web scraping techniques using Python, BeautifulSoup, and Pandas. This project scrapes product data from Amazon India across two scenarios — a single product page and a search results page.

---

## 📁 Project Structure

```
amazon-web-scraping-python/
│
├── amazon_product_scraping.ipynb     # Notebook 1 - Single product scraper
├── amazon_search_scraping.ipynb      # Notebook 2 - Search results scraper
├── amazon_product.csv                # Output - Single product data
├── amazon_search_results.csv         # Output - Search results data
└── README.md
```

---

## 📓 Notebooks

### 1. `amazon_product_scraping.ipynb` — Single Product Page
Scrapes detailed information from a single Amazon product listing.

**Data extracted:**
- Product Title
- Price
- Rating
- Number of Reviews
- Availability

### 2. `amazon_search_scraping.ipynb` — Search Results Page
Scrapes multiple products from an Amazon search results page for the query `oppo find x9 ultra`.

**Data extracted:**
- Product Title
- Price 
- Rating
- Number of Reviews
- Sponsored (Yes/No)

**Total products scraped:** 22

---

## 🛠️ Libraries Used

| Library | Purpose |
|---|---|
| `requests` | Fetching HTML from Amazon |
| `BeautifulSoup` | Parsing and extracting data from HTML |
| `pandas` | Organizing data into DataFrames |
| `time` | Adding delays between requests |

---

## ⚙️ How to Run

1. Clone the repository:
```bash
git clone https://github.com/your-username/amazon-web-scraping-python.git
```

2. Install dependencies:
```bash
pip install requests beautifulsoup4 pandas
```

3. Open Jupyter Notebook:
```bash
jupyter notebook
```

4. Run either notebook from top to bottom.

---

## 🔑 Key Concepts Covered

- Sending HTTP requests with custom headers to mimic a real browser
- Parsing HTML with BeautifulSoup using `find()` and `find_all()`
- Identifying HTML elements using browser Inspect Tool
- Handling missing data with `NaN`
- Cleaning messy data (removing symbols, converting `1.3K` to `1300`)
- Exporting clean data to CSV

---

## ⚠️ Disclaimer

This project is built for **educational purposes only**. Scraping Amazon may violate their [Terms of Service](https://www.amazon.in/gp/help/customer/display.html?nodeId=201909000). Use responsibly and do not use scraped data for commercial purposes.

---

## 👤 Author

**Your Name**  
Aspiring Data Analyst  
[LinkedIn](https://linkedin.com/in/your-profile) • [GitHub](https://github.com/your-username)
