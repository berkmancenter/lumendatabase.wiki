> [!WARNING]  
> This page can be outdated. The latest version of the documentation is located here: https://berkman-klein-center.gitbook.io/lumen-database.

# URL Formats

A search for notices including the term "Lumen" looks like this: https://www.lumendatabase.org/notices/search?
 **&term=Lumen**

For a search that has multiple words, <code>&term-require-all=true</code> is a handy modifier: lumendatabase.org/notices/search?term=Lumen+Project **&term-require-all=true**

To request the search results page in .json format, add the <code>.json</code> extension to the URL like so: lumendatabase.org/notices/search **.json** ?term=Lumen+Project&term-require-all=true

And then to get other search result pages, simply add the <code>&page=</code> modifier:
lumendatabase.org/notices/search.json?sort_by=&term-require-all=true&term=Lumen+Project&utf8=%E2%9C%93 **&page=2**