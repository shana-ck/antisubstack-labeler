# Labeler
Uses the [Skyware labeler](https://github.com/skyware-js/labeler/tree/main) repo

Listens to all new posts via the Jetstream and checks posts with link facets or embeds using regular expressions to determine if it is a Substack link

The labeler will request headers if the regular expression is false, allowing it to detect if it is a custom domain served by Substack

## Setup and Usage
Fork the repo and use the included Dockerfile to run in Docker if you so desire. The labeler is set to run on port 14831 and the metrics are on 14833. You can set up Grafana and Prometheus to scrape the metrics. I've also included an example docker-compose.yml (which provides a path for the database volume and prometheus container) and .env for entering sensitive data like the labeler password and signing key.

Assuming you have gone through the initial steps of setting up a labeler using the Skyware labeler repo linked above, once you have spun up the Docker container you should enter it and run ```npx @skyware/labeler recreate``` and follow the instructions just to ensure that Bluesky is receiving the emitted labels.

The labeler is specifically set up to detect newsletters hosted on Substack, including those with custom domain names. This means that the labeler will be performing a lot of fetch requests on domains that do *not* end in ```*.substack.com```. In order to reduce the number of fetch requests, the ```substack.ts``` file has a list of regular expressions for commonly used URL paths. Additionally, the labeler utilizes a nodecache for the last 1000000 links checked so that if any of the cached domains reappear, the labeler can correctly identify them without having to fetch the URL.

The labeler digests newly created posts from the Bluesky jetstream. It does not check reposts. If the post contains a link or an embed with a link, the labeler will extract the link and check the cache, check if it is a shortened link (like bit.ly or other link shorteners), check if it matches one of the URL path patterns, and if it has not definitively determined by that point if the link leads to a Substack domain, it will fetch the URL and try to extract the header information. If the fetch request fails, the labeler will record it as a negative. False negatives are more desirable than false positives.

The labeler *only* labels posts, not accounts. Journalists and independent writers have been known to migrate from Substack and it does not make sense to label an entire account especially when not everything they post links to a Substack article.

In theory the labeler can be adapted to act as a blacklist labeler for any domain, list of domains, or list of hosting services provided that the user changes the criteria in the ```headercheck.ts``` and ```substack.ts``` files.