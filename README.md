# Web Scraping with Python Selenium: Tutorial for Beginners

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&utm_campaign=banner&groupid=877)

<p align="left">
  <a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%9A%80_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
  <a href="https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%9A_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
  <a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/%F0%9F%93%8A_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
  <a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/%F0%9F%92%AC_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
  <a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>
</p>

[<img src="https://img.shields.io/static/v1?label=&message=python&color=brightgreen" />](https://github.com/topics/python) [<img src="https://img.shields.io/static/v1?label=&message=selenium&color=blue" />](https://github.com/topics/selenium) [<img src="https://img.shields.io/static/v1?label=&message=Web%20Scraping&color=important" />](https://github.com/topics/web-scraping)

- [What is Selenium web scraping?](#what-is-selenium-web-scraping)

- [Installing Selenium](#installing-selenium)
- [Testing](#testing)
- [Scraping with Selenium](#scraping-with-selenium)

- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

In this article, we’ll cover an overview of web scraping with Selenium using a real-life example.

For a detailed tutorial on Selenium, see [our blog](https://oxylabs.io/blog/selenium-web-scraping?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&groupid=877).

## What is Selenium web scraping?

Selenium drives a real browser through the WebDriver protocol. Instead of requesting HTML and parsing the response, your script opens Chrome or Firefox, waits for the page to finish loading, clicks, types and scrolls, and then reads the DOM the browser actually built.

That matters for pages whose content arrives after the first response — anything rendered by JavaScript, loaded on scroll, or hidden behind a form. An HTTP client sees an empty shell; Selenium sees what a visitor sees.

The cost is weight. Every page means a browser process, a driver binary that has to match the browser version, and far more memory and time per request than a plain HTTP call. This tutorial walks through installing Selenium, checking the driver, and collecting book titles, prices and stock status from a live page. For volume, [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&groupid=877) renders pages on its own infrastructure and returns finished HTML or structured JSON, with no browser to run locally.

## Installing Selenium

1. Create a virtual environment:

```sh
python3 -m venv .env
```

2. Install Selenium using pip:

```sh
pip install selenium
```

3. Install Selenium Web Driver. See [this page](https://www.selenium.dev/documentation/webdriver/getting_started/install_drivers/) for details.

## Testing

With virtual environment activated, enter IDLE by typing in `python3`. Enter the following command on IDLE:

```python
>>> from selenium.webdriver import Chrome

```

If there are no errors, move on to the next step. If there is an error, ensure that `chromedriver` is added to the PATH.

## Scraping with Selenium

Import required modules as follows:

```python
from selenium.webdriver import Chrome, ChromeOptions
from selenium.webdriver.common.by import By
```

Add the skeleton of the script as follows:

```python
def get_data(url) -> list:
   ...

def main():
    ...

if __name__ == '__main__':
    main()
```

Create ChromeOptions object and set `headless` to `True`. Use this to create an instance of `Chrome`.

```python
    browser_options = ChromeOptions()
    browser_options.headless = True

    driver = Chrome(options=browser_options)
```

Call the `driver.get` method to load a URL. After that, locate the link for the Humor section by link text and click it:

```python
    driver.get(url)

    element = driver.find_element(By.LINK_TEXT, "Humor")
    element.click()
```

Create a CSS selector to find all books from this page. After that run a loop on the books and find the bookt title, price, stock availability. Use a dictionary to store one book information and add all these dictionaries to a list. See the code below:

```python
 books = driver.find_elements(By.CSS_SELECTOR, ".product_pod")
    data = []
    for book in books:
        title = book.find_element(By.CSS_SELECTOR, "h3 > a")
        price = book.find_element(By.CSS_SELECTOR, ".price_color")
        stock = book.find_element(By.CSS_SELECTOR, ".instock.availability")
        book_item = {
            'title': title.get_attribute("title"),
            'price': price.text,
            'stock': stock. text
        }
        data.append(book_item)

```

Lastly, return the `data` dictionary from this function.

For the complete code, see [main.py](src/main.py).

For a detailed tutorial on Selenium, see [our blog](https://oxylabs.io/blog/selenium-web-scraping?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&groupid=877).

## Practical use cases

| Use case | What it shows |
| --- | --- |
| Installing Selenium | A virtual environment, `pip install selenium` and the matching WebDriver |
| Checking the setup | Importing `Chrome` in the REPL to confirm the driver is on the PATH |
| Running headless | `ChromeOptions` with `headless` enabled, so no window opens |
| Navigating a page | `driver.get()`, then finding a link by its text and clicking it |
| Locating elements | CSS selectors for a product card, its title, price and stock status |
| Collecting results | Looping over the elements and building a list of dictionaries |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### When should I use Selenium instead of Requests?

When the data is not in the first response. If the HTML you receive already contains the values, an HTTP client plus a parser is faster and far lighter. If the page builds itself in the browser, or you have to interact with it first, a driven browser is the simpler route.

### Why does my script fail with a WebDriver error?

Almost always a version or PATH problem: the driver binary does not match the installed browser, or it is not on the PATH. Selenium Manager in Selenium 4 resolves drivers automatically, which removes most of these errors.

### How do I find elements reliably?

Prefer stable attributes — IDs, data attributes, or a CSS selector anchored on a class that describes the component rather than its styling. Selectors copied from browser dev tools tend to be long and break on the next layout change.

### How do I use a proxy with Selenium?

Pass a proxy to the browser options, or run an authenticated proxy through a local helper, since Chrome does not accept credentials in the `--proxy-server` flag. The Python and Java setups are covered in [selenium-proxy-integration-python](https://github.com/oxylabs/selenium-proxy-integration-python) and [selenium-proxy-integration-java](https://github.com/oxylabs/selenium-proxy-integration-java).

### Does headless mode behave the same as a visible browser?

Mostly, but not always — viewport size, fonts and some media features differ, which changes what the page renders. If a selector works in a visible window and not headless, set an explicit window size first.

## Learn more

- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&groupid=877) — managed fetching, rendering and parsing, and its [documentation](https://developers.oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&groupid=877)
- [Selenium web scraping](https://oxylabs.io/blog/selenium-web-scraping?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&groupid=877) — the full tutorial
- [selenium-proxy-integration-python](https://github.com/oxylabs/selenium-proxy-integration-python) — proxy setup for Selenium
- [playwright-web-scraping](https://github.com/oxylabs/playwright-web-scraping) — the same job with Playwright
- [Pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&groupid=877)
- [Web scraping tutorials](https://github.com/oxylabs/web-scraping-tutorials) — the full index of Oxylabs tutorial repositories

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=web-scraping-selenium-python&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
