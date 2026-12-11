# HTTPX vs Requests vs AIOHTTP

[![Oxylabs promo code](https://raw.githubusercontent.com/oxylabs/product-integrations/refs/heads/master/Affiliate-Universal-1090x275.png)](https://oxylabs.io/pages/gitoxy?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&utm_campaign=banner&groupid=877)

<a href="https://oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/🚀_Get_Started-FF6B35?style=for-the-badge" alt="Get started"></a>
<a href="https://developers.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📚_Documentation-4A90E2?style=for-the-badge" alt="Documentation"></a>
<a href="https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&utm_campaign=banner&groupid=877"><img src="https://img.shields.io/badge/📊_Dashboard-2EA44F?style=for-the-badge" alt="Dashboard"></a>
<a href="https://discord.gg/Pds3gBmKMH"><img src="https://img.shields.io/badge/💬_Discord-5865F2?style=for-the-badge" alt="Discord"></a>
<a href="https://www.youtube.com/@oxylabs"><img src="https://img.shields.io/badge/▶️_YouTube-FF0000?style=for-the-badge" alt="YouTube"></a>

This repository compares three Python HTTP clients — [HTTPX](https://www.python-httpx.org/), [Requests](https://requests.readthedocs.io/) and [AIOHTTP](https://docs.aiohttp.org/) — with runnable examples and a measured benchmark, so you can pick the one that fits the workload you have.

See the full overview in our [blog post](https://oxylabs.io/blog/httpx-vs-requests-vs-aiohttp?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877) where we delve deeper into each library.

- [What are HTTPX, Requests and AIOHTTP?](#what-are-httpx-requests-and-aiohttp)
- [How HTTPX compares to the Requests module](#how-httpx-compares-to-the-requests-module)
- [An overview of AIOHTTP](#an-overview-of-aiohttp)
- [HTTPX vs AIOHTTP](#httpx-vs-aiohttp)
- [Performance Comparison of AIOHTTP and HTTPX](#performance-comparison-of-aiohttp-and-httpx)
- [Comparison of HTTPX vs Requests vs AIOHTTP](#comparison-of-httpx-vs-requests-vs-aiohttp)
- [Conclusion](#conclusion)
- [Practical use cases](#practical-use-cases)
- [Why choose Oxylabs?](#why-choose-oxylabs)
- [FAQ](#faq)
- [Learn more](#learn-more)
- [Contacts](#contacts)

## What are HTTPX, Requests and AIOHTTP?

All three are Python HTTP client libraries, and the choice between them comes down to concurrency
model more than features. Requests is synchronous and the long-standing default: one request at a
time, a simple API, no async. AIOHTTP is built for asyncio and is designed to hold many requests
in flight at once. HTTPX sits across both — a Requests-like API that can run synchronously or
asynchronously, with HTTP/2 support.

For web scraping the practical difference shows up at volume. A synchronous client spends most of
its time waiting on the network, so a workload of many small requests finishes far sooner on an
async client. Below the comparison is measured rather than asserted, so you can see where the gap
actually opens.

## How HTTPX compares to the Requests module

See this comparison table of the key differences between the requests and httpx libraries:

| Feature         | Requests       | HTTPX  |
| :------------- | :-------------:| :-----:|
| Async compatibility | ❌         | ✅     |
| HTTP/2 support      | ❌         | ✅     |
| Automatic decoding  | ✅         | ✅     |
| Size                | ✅         | ❌     |
| Performance         | ✅         | ✅🚀   |

Before running the below examples, open up your terminal and install the required libraries:
```bash
python -m pip install requests httpx aiohttp asyncio
```

Below are syntax differences between the two. The following code uses the Requests library to send a GET request:
```python
import requests
response = requests.get("https://example.com")
print(response.text)
```

The equivalent code uses the HTTPX library:
```python
import httpx
response = httpx.get("https://example.com")
print(response.text)
```

Alternatively, you can create an `httpx` client object and use its `get` method:
```python
client = httpx.Client()
response = httpx.get("https://example.com")
```

If you want to send a `POST` request using the requests library, use the post method instead of get as follows:
```python
response = requests.post("https://httpbin.org/post", data= {"name": "John", "age": 30})
```

The syntax using HTTPX is very similar:
```python
response = client.post("https://httpbin.org/post", data={"name": "John", "age": 30})
```

The two libraries are used almost identically in simple synchronous situations. The important difference is that HTTPX allows you to write **asynchronous** code as follows:
```python
import httpx
import asyncio

async def main():
    async with httpx.AsyncClient() as client:
        response = await client.get("https://example.com")
        print(response.text)

asyncio.run(main())
```
HTTPX also includes automatic decoding of JSON and other common formats, which can save developers time and effort when working with responses that include structured data.

See the following example:
```python
import httpx
response = httpx.get("http://httpbin.org/get")
data = response.json()
print(data["headers"]["User-Agent"])
```
The site `http://httpbin.org/get` returns a JSON response.

In comparison, the requests library syntax is almost identical:
```python
import requests
response = requests.get("http://httpbin.org/get")
data = response.json()
print(data["headers"]["User-Agent"])
```
Do note that there is a new version of the HTTP protocol called HTTP/2, which provides far more efficient transport and better performance. If you want to read more about HTTP/2, see this [detailed document](https://http2-explained.haxx.se/). Importantly, HTTPX offers support for HTTP/2 while Requests doesn’t.

To utilize HTTP/2 with the HTTPX library, first, install the optional HTTP/2 component using the pip command:
```bash
pip install 'httpx[http2]'
```

Next, set the optional `http2` flag to `True` when you create an instance of the client as follows:
```python
client = httpx.Client(http2=True)
response = client.get("https://example.com")
print(response.http_version) # Prints HTTP/2
```
## An overview of AIOHTTP
Like HTTPX, AIOHTTP supports standard HTTP methods. It also includes support for cookies, redirects, and custom headers. AIOHTTP is particularly well-suited for making HTTP requests in high-concurrency environments due to its async-first design and efficient use of resources.

Here is an example of making an asynchronous `GET` request using AIOHTTP:
```python
import aiohttp
import asyncio

async def main(): 
    async with aiohttp.ClientSession() as session: 
            async with session.get("https://example.com") as response: 
                print(await response.text())

asyncio.run(main())
```

AIOHTTP also supports making asynchronous `POST` requests and other HTTP methods similarly. Here is an example of making a `POST` request with AIOHTTP:
```python
import aiohttp
import asyncio

async def main(): 
    async with aiohttp.ClientSession() as session: 
            async with session.post("http://httpbin.org/post", data={"key": "value"}) as response: 
                print(await response.text())

asyncio.run(main())
```

If you want to learn more about AIOHTTP, we highly recommend reading [Asynchronous Web Scraping with AIOHTTP](https://oxylabs.io/blog/asynchronous-web-scraping-python-aiohttp?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877).

## HTTPX vs AIOHTTP
See the complete comparison in our [blog post](https://oxylabs.io/blog/httpx-vs-requests-vs-aiohttp?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877#httpx-vs-aiohttp). The major differences of HTTPX and AIOHTTP can be summed up with this table:

| Feature         | HTTPX       | AIOHTTP  |
| :------------- | :-------------:| :-----:|
| Async compatibility | ✅         | ✅     |
| HTTP/2 support      | ✅         | ❌     |
| Performance         | ✅         | ✅🚀   |

## Performance Comparison of AIOHTTP and HTTPX
To compare the performance of AIOHTTP and HTTPX, we can build a simple program that sends multiple asynchronous `GET` requests to a website. Here is an example of such a program:
```python
import asyncio
import time
import httpx
import aiohttp

async def main():
    # Create clients for both the library
    httpx_client = httpx.AsyncClient()
    aiohttp_client = aiohttp.ClientSession()

    try:
        # Send 100 asynchronous GET requests using HTTPX
        start_time = time.perf_counter()
        tasks = [httpx_client.get("https://example.com") for _ in range(100)]
        await asyncio.gather(*tasks)
        end_time = time.perf_counter()
        print(f"HTTPX: {end_time - start_time:.2f} seconds")

        # Send 100 asynchronous GET requests using AIOHTTP
        start_time = time.perf_counter()
        tasks = [aiohttp_client.get("https://example.com") for _ in range(100)]
        await asyncio.gather(*tasks)
        end_time = time.perf_counter()
        print(f"AIOHTTP: {end_time - start_time:.2f} seconds")
    finally:
        # Close client sessions
        await aiohttp_client.close()
        await httpx_client.aclose()

asyncio.run(main())
```
Here are the results of running this code on a mac with an M1 processor and gigabit internet:

**HTTPX**: `1.22` seconds

**AIOHTTP**: `1.19` seconds

If we run the same code for `1000` requests, the numbers change significantly:

**HTTPX**: `10.22` seconds

**AIOHTTP**: `3.79` seconds

As we can see, AIOHTTP is faster than HTTPX in this case. However, it’s important to note that the performance difference between the two libraries may vary depending on the specific use case and hardware.

## Comparison of HTTPX vs Requests vs AIOHTTP

| Feature                   | HTTPX | Requests | AIOHTTP |
|:---------------------------|:-------:|:----------:|:---------:|
| Async compatible         | Yes   | No       | Yes     |
| Sync compatible          | Yes   | Yes      | No      |
| Automatic JSON decoding  | Yes   | Yes      | No      |
| HTTP/2 support           | Yes   | No       | No      |
| Cookies                   | Yes   | Yes      | Yes     |
| Redirects                 | Yes   | Yes      | Yes     |
| Authentication            | Yes   | Yes      | Yes     |
| Custom headers            | Yes   | Yes      | Yes     |
| Streaming responses       | Yes   | Yes      | Yes     |
| Size                      | Large | Smaller  | Smaller |
| Performance               | Good  | Good     | Excellent |

## Conclusion
Ultimately, the choice of an HTTP client library will depend on the specific needs of your project. Requests may be the best choice if you need a simple and easy-to-use library. If you need a more feature-rich library with async support, HTTPX could be a better fit.

It's worth noting that HTTPX and AIOHTTP are not the only options for making HTTP requests in Python. Many other libraries are available, each with its own features and trade-offs. Some other popular choices include http.client, urllib3, and httplib2.

Also, if you would like to try an all-in-one web scraping solution, check our [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877) to gather real-time public information from most websites.

## Practical use cases

| Use case | Which library fits |
| --- | --- |
| Choosing a client for a scraper | Match the library to the shape of the workload before writing the collection code |
| Migrating to async | HTTPX, which keeps a Requests-like API while adding an async client |
| High-concurrency collection | AIOHTTP or HTTPX's async client, where many requests are in flight at once |
| Benchmarking | The comparison in this repository, re-run against your own targets and conditions |
| HTTP/2 targets | HTTPX, the only one of the three with HTTP/2 support — installed as the `httpx[http2]` extra |
| A small synchronous script | Requests, where a single request at a time is all the job needs |

## Why choose Oxylabs?

- **Access handled for you:** JavaScript rendering, proxy rotation and traffic challenges are the service's problem, not your code's.
- **Built for scale:** the same infrastructure behind millions of daily requests, with a 195+ country proxy pool underneath.
- **Output you can use:** Markdown, HTML, structured JSON or a screenshot, chosen per request.
- **Pay for results, not attempts:** you are charged for successfully delivered results — see [pricing](https://oxylabs.io/products/web-api/scrape/pricing?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877).
- **Support around the clock:** 24/7 support, trusted by 15,000+ clients globally.

To evaluate our products before purchasing, you may request a free trial by submitting an inquiry. Free trials are subject to approval and involve no upfront commitment.

## FAQ

### Which library is fastest?

For a single request the difference is small. Across many concurrent requests the async clients — AIOHTTP and HTTPX in async mode — pull well ahead of Requests, because the time is spent waiting on the network rather than on CPU. The benchmark below shows the shape of that gap.

### Can I use a proxy with all three?

Yes. All three support HTTP and HTTPS proxies with username and password authentication, though the parameter name and format differ between them.

### Should I move an existing project off Requests?

Only if concurrency is your bottleneck. Requests is perfectly good for sequential work, and HTTPX's similar API makes the move straightforward later if the workload grows.

### Does HTTPX support HTTP/2?

Yes, with the optional HTTP/2 extra installed. Requests does not, and AIOHTTP did not at the time of writing — check the current docs, as this changes.

### Which should I use with Oxylabs proxies?

Any of them. [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877) and [Datacenter Proxies](https://oxylabs.io/products/datacenter-proxies?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877) are standard HTTP proxies, so they work with whichever client suits your workload.

## Learn more

- [HTTPX vs Requests vs AIOHTTP](https://oxylabs.io/blog/httpx-vs-requests-vs-aiohttp?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877) — the full write-up behind this repository
- [Residential Proxies](https://oxylabs.io/products/residential-proxy-pool?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877) — for collection that needs consumer-grade IPs
- [Web API](https://oxylabs.io/products/web-api?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877) — when you would rather not run the client layer at all
- [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877) — credentials, usage and live chat

## Contacts

If you have questions or need support, reach out at [support@oxylabs.io](mailto:support@oxylabs.io), through live chat on the [Oxylabs Dashboard](https://dashboard.oxylabs.io/?utm_source=github&utm_medium=referral&utm_content=httpx-vs-requests-vs-aiohttp&groupid=877), or join our [Discord community](https://discord.gg/Pds3gBmKMH). You can also watch on [YouTube](https://www.youtube.com/@oxylabs) and follow Oxylabs on [GitHub](https://github.com/oxylabs). For enterprise inquiries, contact your dedicated account manager.
