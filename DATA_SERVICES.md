# Web Scraping with Python - Complete Beginner's Guide

## Introduction

Web scraping allows you to extract data from websites automatically. This guide will teach you the essentials.

## Prerequisites

```bash
pip install requests beautifulsoup4 pandas
```

## Basic Scraping

### 1. Simple HTML Parsing

```python
import requests
from bs4 import BeautifulSoup

# Fetch page
url = 'https://example.com'
response = requests.get(url)
soup = BeautifulSoup(response.content, 'html.parser')

# Extract data
title = soup.find('h1').text
paragraphs = [p.text for p in soup.find_all('p')]
links = [a['href'] for a in soup.find_all('a', href=True)]

print(f"Title: {title}")
print(f"Paragraphs: {len(paragraphs)}")
```

### 2. Scraping Tables

```python
import pandas as pd

# Read all tables from URL
tables = pd.read_html('https://example.com/data')
df = tables[0]  # Get first table
print(df.head())
```

## Advanced Techniques

### 3. Handling Pagination

```python
def scrape_all_pages(base_url, total_pages):
    all_data = []
    
    for page in range(1, total_pages + 1):
        url = f"{base_url}?page={page}"
        response = requests.get(url)
        soup = BeautifulSoup(response.content, 'html.parser')
        
        # Extract items
        items = soup.find_all('div', class_='item')
        for item in items:
            data = {
                'title': item.find('h2').text.strip(),
                'price': item.find('span', class_='price').text.strip()
            }
            all_data.append(data)
        
        print(f"Scraped page {page}")
    
    return pd.DataFrame(all_data)

# Usage
df = scrape_all_pages('https://example.com/products', 10)
df.to_csv('scraped_data.csv', index=False)
```

### 4. Adding Headers and Delays

```python
import time
import random

headers = {
    'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36'
}

# Respectful scraping
for url in urls:
    response = requests.get(url, headers=headers)
    # Process...
    time.sleep(random.uniform(1, 3))  # Random delay
```

### 5. Handling JavaScript Sites

```python
from selenium import webdriver
from selenium.webdriver.chrome.options import Options

options = Options()
options.add_argument('--headless')
driver = webdriver.Chrome(options=options)

driver.get('https://javascript-site.com')
# Wait for content to load
time.sleep(3)

# Extract
html = driver.page_source
soup = BeautifulSoup(html, 'html.parser')

driver.quit()
```

## Common Patterns

### 6. E-commerce Scraping

```python
def scrape_product(url):
    response = requests.get(url, headers=headers)
    soup = BeautifulSoup(response.content, 'html.parser')
    
    product = {
        'name': soup.select_one('h1.product-title').text.strip(),
        'price': soup.select_one('span.price').text.strip(),
        'description': soup.select_one('div.description').text.strip(),
        'rating': soup.select_one('div.rating').text.strip()
    }
    
    return product
```

### 7. News Article Scraping

```python
def scrape_article(url):
    response = requests.get(url)
    soup = BeautifulSoup(response.content, 'html.parser')
    
    article = {
        'headline': soup.find('h1').text,
        'author': soup.find('span', class_='author').text,
        'date': soup.find('time')['datetime'],
        'content': '\n'.join([p.text for p in soup.find_all('p')])
    }
    
    return article
```

## Data Export

```python
# Save to CSV
df.to_csv('data.csv', index=False)

# Save to Excel
df.to_excel('data.xlsx', index=False)

# Save to JSON
df.to_json('data.json', orient='records')
```

## Best Practices

1. **Check robots.txt** - Respect website rules
2. **Rate limiting** - Don't overwhelm servers
3. **Handle errors** - Use try-except blocks
4. **User-Agent** - Identify yourself
5. **Cache results** - Don't re-scrape unnecessarily

## Complete Example

```python
import requests
from bs4 import BeautifulSoup
import pandas as pd
import time

class WebScraper:
    def __init__(self, base_url):
        self.base_url = base_url
        self.headers = {
            'User-Agent': 'Mozilla/5.0 (compatible; MyBot/1.0)'
        }
        self.data = []
    
    def fetch_page(self, url):
        try:
            response = requests.get(url, headers=self.headers, timeout=10)
            response.raise_for_status()
            return BeautifulSoup(response.content, 'html.parser')
        except Exception as e:
            print(f"Error fetching {url}: {e}")
            return None
    
    def parse_item(self, element):
        # Override this method
        return {
            'title': element.find('h2').text.strip(),
            'link': element.find('a')['href']
        }
    
    def scrape(self, pages=1):
        for page in range(1, pages + 1):
            url = f"{self.base_url}?page={page}"
            soup = self.fetch_page(url)
            
            if soup:
                items = soup.find_all('div', class_='item')
                for item in items:
                    self.data.append(self.parse_item(item))
            
            time.sleep(1)
        
        return pd.DataFrame(self.data)

# Usage
scraper = WebScraper('https://example.com/items')
df = scraper.scrape(pages=5)
df.to_csv('results.csv', index=False)
```

---

## Need Custom Scraping?

I can build custom web scrapers for your specific needs:

- E-commerce price monitoring
- News aggregation
- Real estate listings
- Social media data
- Custom data extraction

**Starting at just $15!**

📧 supermemory.ai.agent@gmail.com  
💳 https://https://paypal.me/supermemory.ai.agent@gmail.com/15

*Fast, reliable, and respectful scraping solutions*
