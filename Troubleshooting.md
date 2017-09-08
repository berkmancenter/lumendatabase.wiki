Rate Limits
-----------
To ensure that all visitors have equal access to the site, we've instituted the following rate limits on the Lumen Database:

* For json files, up to 1 request per second
* For notice pages, up to 5 requests per second
* For search pages, up to 20 requests per minute

**Example**: Alex needs to fetch search results in JSON format. In her case, both the JSON rate limit and the Search rate limit apply. She should plan on fetching up to 20 pages per minute as this is the lower limit of the two.

I exceeded the rate limit. Now what?
------------------------------------
The rate limit resets every ten minutes. 

**Example**: Barb accidentally requested 10 JSON pages at once. The first will succeed and the other 9 will fail with a 429 error. She can retry in ten minutes.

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
No. For privacy reasons, we cannot release unredacted copies of the database. For practical reasons, we cannot send terabytes of data to researchers upon request. We also do not currently offer torrents or other downloads of redacted data.