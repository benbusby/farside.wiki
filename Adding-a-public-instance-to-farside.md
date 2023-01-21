Farside has a [list of public instances](https://github.com/benbusby/farside/blob/main/services-full.json) in this repo. But for some services, it pulls in instances from the parent project. So if you want to add a service to Farside, here is a table that explains which files would need to be edited for which service:

|Service|Where to edit|Instructions|
|---|---|---|
|Nitter|Farside|[Edit services-full.json](https://github.com/benbusby/farside/blob/main/services-full.json)|
|Piped|Farside|[Edit services-full.json](https://github.com/benbusby/farside/blob/main/services-full.json)|
|Lingva|Farside|[Edit services-full.json](https://github.com/benbusby/farside/blob/main/services-full.json)|
|Rimgo|Farside|[Edit services-full.json](https://github.com/benbusby/farside/blob/main/services-full.json)|
|Wikiless|Farside|[Edit services-full.json](https://github.com/benbusby/farside/blob/main/services-full.json)|
|Librarian|Farside|[Edit services-full.json](https://github.com/benbusby/farside/blob/main/services-full.json)|
|Proxitok|Farside|[Edit services-full.json](https://github.com/benbusby/farside/blob/main/services-full.json)|
|Librex|Parent|[See "How to add your instance to the list"](https://github.com/hnhx/librex/wiki/How-to-add-your-instance-to-the-list)|
|Quetre|Parent|[Edit misc/instances.txt](https://github.com/benbusby/whoogle-search/blob/main/misc/instances.txt)|
|Libremdb|Parent|[Edit misc/instances.txt](https://github.com/benbusby/whoogle-search/blob/main/misc/instances.txt)|
|Searx|Parent|[See searxng/searx-instances](https://github.com/searxng/searx-instances)|
|Libreddit|Parent|[See libreddit/libreddit-instances](https://github.com/libreddit/libreddit-instances)|
|Invidious|Parent|[Edit docs/instances.md](https://github.com/iv-org/documentation/blob/master/docs/instances.md)|
|Scribe|Parent|[Edit docs/instances.md](https://git.sr.ht/~edwardloveall/scribe/tree/main/docs/instances.md)|
|teddit|Parent|[Edit instances.json](https://codeberg.org/teddit/teddit/src/branch/main/instances.json)|
|Libreddit|Parent|[See libreddit/libreddit-instances](https://github.com/libreddit/libreddit-instances)|
|SimplyTranslate|Parent|[See "List of Instances"](https://codeberg.org/SimpleWeb/SimplyTranslate-Web/src/branch/master#list-of-instances)|

# FAQ
### How long does it take for my instance to show up on farside.link?
The deployed Farside site is updated every 24 hours. So it could take up to 24 hours.

### What's the difference between services-full.json and services.json?
[services-full.json](https://github.com/benbusby/farside/blob/main/services-full.json) contains all of the instances. [services.json](https://github.com/benbusby/farside/blob/main/services.json) is the same list but with [services proxied by Cloudflare](https://github.com/benbusby/farside#regarding-cloudflare) removed.

### My whoogle instance isn't showing up sometimes. Why?
Your instance is probably being rate limited. Farside checks your instance every 5 minutes and removes you from the list if you are being rate-limited.
