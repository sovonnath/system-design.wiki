Distributed web crawler

Requirements:
1. Crawl and index the web only for html pages
2. Optimize the latency to crawl the web
3. Be polite
NFR:
1. Total web pages = 1B
2. Each page is 10 Kb in average

API:
There are no api for this. This is a back end application.

HLD:
Before we optimize this for a distributed environment, let's just build this for one data center.

![image](https://user-images.githubusercontent.com/13222185/154180323-dfe2278e-d6ce-4dc4-b9f2-15fd97051179.png)
