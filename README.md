# pinscrape

<p style="text-align: center">
    <img src="image/banner.png" alt="Logo" width="80%">
</p>

[![built with Python3](https://img.shields.io/badge/built%20with-Python3.6+-red.svg)](https://www.python.org/)

### Project ownership and credits
- **Original author**: Atul Kumar Singh (creator of the original [`pinscrape`](https://github.com/iamatulsingh/pinscrape) project).
- **Current maintainer of this fork**: SIKIRU Olusegun Joshua.
- **License**: MIT (the original MIT license and notices are preserved, as required).

### What it does
- **scraper**: Scrapes Pinterest images indirectly via Bing search results.
- **Pinterest**: Uses Pinterest’s web API-style endpoints to search for pins and download images.

### Install locally (from this repo)

```bash
pip install -r requirements.txt
```

### Basic usage

```python
from pinscrape import scraper, Pinterest

keyword = "messi"
output_folder = "output"
proxies = {}
number_of_workers = 10
images_to_download = 1


def using_search_engine():
    details = scraper.scrape(
        keyword,
        output_folder,
        proxies,
        number_of_workers,
        images_to_download,
        sleep_time=2,
    )
    if details["isDownloaded"]:
        print("\nDownloading completed !!")
        print(f"\nTotal urls found: {len(details['extracted_urls'])}")
        print(f"\nTotal images downloaded (including duplicate images): {len(details['urls_list'])}")
        print(details)
    else:
        print("\nNothing to download !!", details)


def using_pinterest_apis():
    p = Pinterest(proxies=proxies, sleep_time=2)  # you can also pass `user_agent` here.
    images_url = p.search(keyword, images_to_download)
    p.download(url_list=images_url, number_of_workers=number_of_workers, output_folder=output_folder)
    board_details = p.get_pin_details(username="canva", board="design-trends")
    # you can now check any board details of a user.
    print(board_details)
    print(board_details.get("resource_response", {}).get("data", {}).get("created_at"))
```

