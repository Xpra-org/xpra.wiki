# Current Versions
There are usually 2 versions supported concurrently and one in development which you can [download](./Download) from the [github repository](https://github.com/Xpra-org/xpra):
|Version|Details|Planned EOL Date|
|:------|-------|----------------|
|[v5.x](../../tree/v5.x)|LTS version|2026|
|[v6.2.x](../../tree/v6.2.x)|Current version|Q1 2025|
|[v6.3.x](../../tree/v6.2.x)|Soon to be released|Q3 2025|
|[master](../../tree/)|the current development tree (will become v6.4)|TBC|

New major versions are generally released at least once a year (more or less - when it is ready), followed by minor updates as needed.  
You can find some statistics on an older version of the project here: [openhub: xpra](https://www.openhub.net/p/xpra).


# Compatibility

Versions older than 5.0 are **no longer** supported.  
[Some platforms](./Platforms) have more restricted support.  
The [html5 client](https://github.com/Xpra-org/xpra-html5) is compatible with all currently supported versions, though some features may require newer versions of the server.

If your distributor ships an older version or an EOL version, you should complain to them for not updating a package with known bugs and serious vulnerabilities - more information here: [Distribution Packages](./Distribution-Packages)


***


You can mix versions between the clients and servers, as long as they are reasonably up to date.  
Versions 5.x are compatible with all versions since v3.1 (except for Python 2 builds of v3.1.x).  
Version 6 drops compatibility with versions older than 5.


# Binaries

You can find binaries for tagged versions for the [supported platforms](./Platforms) here: https://xpra.org/dists/

You may find beta builds of any branch or trunk here: https://xpra.org/beta/

More download information here: [downloads](./Download)


# Unsupported Versions

<details>
  <summary>Do not use!</summary>

|Version|EOL Date|
|-------|--------|
|v0.14.x LTS|2017-01|
|v0.15.x|2016-02|
|v0.16.x|2016-03|
|v0.17.x|2016-10|
|v1.0.x LTS|2020|
|v2.0.x|2017-07|
|v2.1.x|2017-12|
|v2.2.x|2018-05|
|v2.3.x|2018-10|
|v2.4.x|2019-03|
|v2.5.x|2019-09|
|v3.0.x LTS|2021-10|
|v3.1.x LTS|2023-08|
|v4.0.x|2021-02|
|v4.1.x|2021-05|
|v4.2.x|2021-12|
|v4.3.x|2022-10|
|v4.4.x|2023-08|
|v6.0.x|2024-07|
|v6.1.x|2024-10|
</details>