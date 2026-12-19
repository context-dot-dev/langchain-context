# [![Context.dev LangChain Tools](https://raw.githubusercontent.com/context-dot-dev/langchain-context/main/docs/assets/context-dev-langchain.png)](https://www.context.dev/)

<p align="center">
  <a href="https://github.com/context-dot-dev/langchain-context/actions/workflows/test.yml"><img alt="CI" src="https://shieldcn.dev/github/ci/context-dot-dev/langchain-context.svg?workflow=test.yml&amp;branch=main&amp;size=xs&amp;variant=secondary"></a>
  <a href="https://www.python.org/"><img alt="Python" src="https://shieldcn.dev/badge/python-3.10--3.14.svg?size=xs&amp;variant=secondary"></a>
  <a href="https://opensource.org/licenses/MIT"><img alt="License" src="https://shieldcn.dev/badge/license-MIT.svg?size=xs&amp;variant=secondary"></a>
</p>

<p align="center">
  <a href="https://link.context.dev/linkedingh"><picture><source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Follow_us_on_LinkedIn-0A66C2.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=ri:FaLinkedin"><img alt="Follow us on LinkedIn" src="https://shieldcn.dev/badge/Follow_us_on_LinkedIn-0A66C2.svg?size=xs&amp;logoColor=fff&amp;logo=ri:FaLinkedin"></picture></a>
  <a href="https://link.context.dev/xgh"><picture><source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Follow_us_on_X-000000.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=x"><img alt="Follow us on X" src="https://shieldcn.dev/badge/Follow_us_on_X-000000.svg?size=xs&amp;logoColor=fff&amp;logo=x"></picture></a>
  <a href="https://link.context.dev/contextgh"><picture><source media="(max-width: 500px)" srcset="https://shieldcn.dev/badge/Visit_Context.dev-2563EB.svg?size=xs&amp;fontSize=9.25&amp;font=roboto&amp;padX=3&amp;iconSize=9&amp;gap=2&amp;logoColor=fff&amp;logo=data:image/svg%2Bxml;base64%2CPHN2ZyB2aWV3Qm94PSIwIDAgNzcyLjMyIDUzMS4yIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yODcuNTYsMEg3NDUuMjZBMjcuMDYsMjcuMDYsMCwwLDEsNzcyLjMyLDI3LjA2VjQ4NC43N0EyNy4wNiwyNy4wNiwwLDAsMSw3NDUuMjYsNTExLjgzSDI4NC41MUEyNC4wMSwyNC4wMSwwLDAsMSwyNjAuNSw0ODcuODJWMjcuMDZBMjcuMDYsMjcuMDYsMCwwLDEsMjg3LjU2LDBaTTI2MC41LDM1OC4yOGExNTMuNTUsMTUzLjU1LDAsMSwwLDMwNy4xLDBhMTUzLjU1LDE1My41NSwwLDEsMCwtMzA3LjEsMFoiLz48Y2lyY2xlIGN4PSIxNTMuNTUiIGN5PSIzNzcuNjQiIHI9IjE1My41NSIvPjwvc3ZnPg%3D%3D"><img alt="Visit Context.dev" src="https://shieldcn.dev/badge/Visit_Context.dev-2563EB.svg?size=xs&amp;logoColor=fff&amp;logo=data:image/svg%2Bxml;base64%2CPHN2ZyB2aWV3Qm94PSIwIDAgNzcyLjMyIDUzMS4yIj48cGF0aCBmaWxsLXJ1bGU9ImV2ZW5vZGQiIGQ9Ik0yODcuNTYsMEg3NDUuMjZBMjcuMDYsMjcuMDYsMCwwLDEsNzcyLjMyLDI3LjA2VjQ4NC43N0EyNy4wNiwyNy4wNiwwLDAsMSw3NDUuMjYsNTExLjgzSDI4NC41MUEyNC4wMSwyNC4wMSwwLDAsMSwyNjAuNSw0ODcuODJWMjcuMDZBMjcuMDYsMjcuMDYsMCwwLDEsMjg3LjU2LDBaTTI2MC41LDM1OC4yOGExNTMuNTUsMTUzLjU1LDAsMSwwLDMwNy4xLDBhMTUzLjU1LDE1My41NSwwLDEsMCwtMzA3LjEsMFoiLz48Y2lyY2xlIGN4PSIxNTMuNTUiIGN5PSIzNzcuNjQiIHI9IjE1My41NSIvPjwvc3ZnPg%3D%3D"></picture></a>
</p>

This package contains the LangChain integration for [Context.dev](https://www.context.dev),
an API for turning the live web into reliable data for AI applications. It gives agents
native tools for web search, scraping, crawling, structured extraction, document parsing,
brand intelligence, website monitoring, screenshots, and asynchronous batch jobs.

## Quick install

```bash
pip install -U langchain-context
```

## Try without an API key

Web search and web scrape work without an API key, so an agent can make its first call
with no account, signup, or key:

```python
from langchain_context import ContextScrape, ContextSearch

results = ContextSearch().invoke({"query": "latest Next.js release"})
page = ContextScrape().invoke({"url": "https://example.com"})
```

With no key configured, `ContextSearch`, `ContextScrape`, and `ContextWebScrapeHtml` send
requests without an `Authorization` header. Keyless requests cover the basic options:
search returns result URLs, titles, and descriptions, and scrape returns a page's Markdown
or HTML. Options such as Markdown content in search results, highlights, screenshots,
browser actions, custom headers, and country targeting need a key. Keyless requests are rate
limited and never billed, and the limits can change. If one is refused, the error says why.

Every other tool raises `ContextConfigurationError` until a key is set. For production
code, anything beyond basic search and scrape, or higher volume,
[create a free account](https://www.context.dev/signup) and use an API key. Agents can get
one through the [agent signup flow](https://www.context.dev/auth.md).

## API key

Set your API key as the `CONTEXT_DEV_API_KEY` environment variable, or pass `api_key=...`
to any tool or toolkit. `CONTEXT_API_KEY` is still read when `CONTEXT_DEV_API_KEY` is not
set.

```bash
export CONTEXT_DEV_API_KEY="your-api-key"
```

## Tools

Each Context.dev capability is available as a LangChain `BaseTool`:

```python
from langchain_context import ContextScrape, ContextSearch

search = ContextSearch()
results = search.invoke(
    {
        "query": "latest official Stripe product announcements",
        "includeDomains": ["stripe.com"],
        "numResults": 10,
    }
)

scrape = ContextScrape()
page = scrape.invoke({"url": "https://stripe.com/newsroom"})
```

The most common tools have short aliases:

| Tool | Purpose |
| --- | --- |
| `ContextSearch` | Search the live web |
| `ContextScrape` | Scrape one URL as clean Markdown |
| `ContextCrawl` | Crawl linked pages from a website |
| `ContextSitemap` | Discover or search a site's URLs |
| `ContextExtract` | Extract structured data using a JSON schema |
| `ContextParse` | Parse PDFs and other documents into Markdown |

Dedicated classes are also available for HTML, images, screenshots, style guides,
fonts, company classifications, brand profiles, monitors, and batch jobs.

## Toolkit

Give an agent the complete safe-by-default Context.dev toolkit:

```python
from langchain_context import ContextToolkit

tools = ContextToolkit().get_tools()
```

Or keep the tool list focused:

```python
from langchain_context import (
    ContextBatchToolkit,
    ContextBrandToolkit,
    ContextMonitorToolkit,
    ContextWebToolkit,
)

web_tools = ContextWebToolkit().get_tools()
brand_tools = ContextBrandToolkit().get_tools()
monitor_tools = ContextMonitorToolkit().get_tools()
batch_tools = ContextBatchToolkit().get_tools()
```

Write operations and browser actions are opt-in. Enable them only for agents that
should be allowed to create or modify Context.dev resources or interact with forms
on third-party websites:

```python
tools = ContextToolkit(
    include_write_tools=True,
    allow_browser_actions=True,
).get_tools()
```

All toolkits accept `api_key`, `api_base`, and `timeout`. `api_base` defaults to
`https://api.context.dev/v1` and can also be set with `CONTEXT_API_BASE`.

## Parse documents

`ContextParse` accepts base64-encoded bytes so files remain compatible with
LangChain's JSON tool-call interface:

```python
import base64
from pathlib import Path

from langchain_context import ContextParse

file_bytes = Path("report.pdf").read_bytes()
result = ContextParse().invoke(
    {
        "fileBase64": base64.b64encode(file_bytes).decode("ascii"),
        "fileName": "report.pdf",
    }
)
```

## Async

Every tool supports LangChain's asynchronous interface:

```python
from langchain_context import ContextSearch

result = await ContextSearch().ainvoke(
    {"query": "latest Context.dev product announcements"}
)
```

## Coverage

The package exposes all 33 API-backed tools in Context.dev's public MCP catalog.
The MCP-only `get-brand` visual card is host UI; `ContextBrandRetrieve` returns the
same underlying brand data as structured output for LangChain applications.

## Documentation

- [LangChain integration source](https://github.com/context-dot-dev/langchain-context)
- [Context.dev documentation](https://docs.context.dev)
- [Context.dev API reference](https://docs.context.dev/api-reference)
- [Context.dev homepage](https://www.context.dev)
