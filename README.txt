CALL CHAIN
  main.py -> tg.py handler -> search.search_site(browser, site_url, query)
          -> browser.get_driver() -> scrape -> Item list -> tg.py formats and sends

RULES
  browser.py : knows Chromium only
  search.py  : knows the website only
  tg.py      : knows Telegram only
  main.py    : wires them together

TERMUX SETUP
  pkg install chromium chromedriver   (x11-repo needed)
  which chromium ; which chromedriver
  pip install selenium python-telegram-bot rapidfuzz
  chromedriver version must match Chromium 158.x
