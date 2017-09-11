# Initial Steps
When fetching pages on the site, please keep in mind that these requests must:
* use a custom user agent -- default user agents like `curl`, `libcurl`, and `scrapertron5000` are blocked by default
* follow the [rate limits](https://github.com/berkmancenter/lumendatabase/wiki/Troubleshooting#rate-limits) for the type of page you're requesting
* not come from an IP that's [been blocked](https://github.com/berkmancenter/lumendatabase/wiki/Troubleshooting#no-i-really-exceeded-the-rate-limit)

# Error Pages
**429 Too Many Requests, Too Quickly**: If you exceed the [rate limit](https://github.com/berkmancenter/lumendatabase/wiki/Troubleshooting#rate-limits) or do not have a custom user-agent, you will encounter a 429 error as your request.

**420 Increase Your Calm**: If you exceed the search page [rate limit](https://github.com/berkmancenter/lumendatabase/wiki/Troubleshooting#rate-limits), you will encounter a 420 error. <!-- plz do not blaze our server thanks -->

**404 Page Not Found**: You appear to be requesting a page that doesn't exist.

**301 / 300 Page Redirect**: This can happen if you're attempting to fetch a page on the old ChillingEffects site, or one that has otherwise changed its URL.

**500 Error**: You may have been automatically banned by the system for excessive scraping activity or unauthorized vulnerability testing. Contact us to resolve this issue.

**502 / 503 Server Errors**: We are currently working on the site and it will be back online shortly. Thanks for your patience.

# Rate Limits
To ensure that all visitors have equal access to the site, we've instituted the following rate limits on the Lumen Database:

* For json files, up to 1 request per second
* For notice pages, up to 5 requests per second
* For search pages, up to 20 requests per minute

**Example**: Alex needs to fetch search results in JSON format. In her case, both the JSON rate limit and the Search rate limit apply. She should plan on fetching up to 20 pages per minute as this is the lower limit of the two.

I exceeded the rate limit. Now what?
------------------------------------
The rate limit resets every ten minutes. 

**Example**: Barb accidentally requested 10 JSON pages at once. The first will succeed and the other 9 will fail with a 429 error. She can retry in ten minutes.

No, I *really* exceeded the rate limit... 
-----------------------------------------
We automatically ban IP addresses that far exceed the average daily requests or that conduct unauthorized vulnerability testing.  [Email](team@lumendatabase.org) us to resolve the ban.

How many pages can I fetch?
---------------------------
All of them. But only within the rate limits defined above.

But I need millions of notices for my research project!
-------------------------------------------------------
At a rate of up to 86400 json requests per day, it will take approximately 12 days to fetch one million results.

Without an API key **_and advance notice of your project needs_**, your access may be further limited.  If planning a large scraping project, please contact us as far in advance as possible so that we can discuss how best to meet your research needs.

However, if you require millions of notices, we _highly recommend_ narrowing the scope of your Lumen requests.

Can't you just give me a database dump or something?
----------------------------------------------------
No. For privacy reasons, we cannot release unredacted copies of the database. For practical reasons, we cannot send terabytes of data to researchers upon request. We also do not currently offer torrents or other downloads of redacted data aside from the website.

# I am facing an issue that isn't mentioned here
Please email us at team@lumendatabase.org, and be sure to include:
* Your API key, if any
* Basic info about your research project, if applicable
* Your IP address
* Your custom user-agent