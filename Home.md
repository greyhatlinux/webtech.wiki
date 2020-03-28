# Welcome to the webtech wiki!

**Webtech**  is a thriving project which provides insights into a website by identifying technologies implanted in it. 
The goal is to help web-developes, web-app researchers and security analysts to identify the technologies used in a website using command line interface.

The web interface in currently under development and will soon be deployed with refined user interface and making it more friendly for non-tech users to get started with.

## Installation
Webtech is available on pip

``` pip install webtech ```

It can be also installed via setup.py in the repository's root directory.

```
pip install -r requirements.txt
python setup.py install --user
```

One can also use webtech as a python library in a project 

``` import webtech```

## Usage 

Using it from CLI 
```
webtech -u https://example.com
```

OR 

using it from a python project 
```
import webtech

wt = webtech.WebTech(options={'json': True})

try:
  report = wt.start_from_url('https://example.com')
  print(report)
except webtech.utils.ConnectionException:
  print("Connection error")

```

## Help 
webetch has its manual for getting started 

```
webetch -h
Usage: webtech [options]

Options:
  -h, --help            show this help message and exit
  -u URLS, --urls=URLS  url(s) to scan
  --ul=URLS_FILE, --urls-file=URLS_FILE
                        url(s) list file to scan
  --ua=USER_AGENT, --user-agent=USER_AGENT
                        use this user agent
  --rua, --random-user-agent
                        use a random user agent
  --db=DB_FILE, --database-file=DB_FILE
                        custom database file
  --oj, --json          output json-encoded report  
  --og, --grep          output grepable report
  --udb, --update-db    force update of remote db files
  --timeout=TIMEOUT     maximum timeout for scrape requests
```