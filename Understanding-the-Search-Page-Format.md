# URL Formats

A search for notices including the term "Lumen" looks like this: https://www.lumendatabase.org/notices/search?utf8=%E2%9C%93**&term=Lumen**&sort_by=

For a search that has multiple words, <code>&term-require-all=true</code> is a handy modifier: https://lumendatabase.org/notices/search?utf8=%E2%9C%93&term=Lumen+Project**&term-require-all=true**&sort_by=

To request the search results page in .json format, add the <code>.json</code> extension to the URL like so: https://lumendatabase.org/notices/search**.json**?utf8=%E2%9C%93&term=Lumen+Project&term-require-all=true&sort_by=date_received+desc

And then to get other pages, simply add the <code>&page=</code> modifier:
https://www.lumendatabase.org/notices/search.json?sort_by=&term-require-all=true&term=Lumen+Project&utf8=%E2%9C%93**&page=2**