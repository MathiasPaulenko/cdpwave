# Connect to an Existing Browser

If Chrome is already running with remote debugging enabled, connect to it instead of launching a new process.

## Start Chrome manually

```bash
google-chrome --remote-debugging-port=9222 --headless=new
```

Or on Windows:

```powershell
chrome.exe --remote-debugging-port=9222 --headless=new
```

## Connect with cdpwave

```python
from cdpwave import CDPClient

client = await CDPClient.connect(host="localhost", port=9222)
```

`CDPClient.connect` uses HTTP discovery (`/json/version`) to find the WebSocket URL. No browser process is managed — closing the client only closes the WebSocket, not the browser.

### Direct WebSocket URL

If you already know the WebSocket URL, skip HTTP discovery entirely:

```python
client = await CDPClient.connect(ws_url="ws://localhost:9222/devtools/browser/abc-123")
```

This is useful when the HTTP discovery endpoint is unavailable or behind a proxy.

### Attach to an existing tab on a hosted browser

Pass the complete browser-level `wss://` URL supplied by your provider. Its path or query may contain credentials, so read the URL from a secret-backed environment variable and keep it out of shared logs and source code.

`get_pages()` still asks the configured HTTP host and port for `/json/list` (by default, `localhost:9222`). If your provider only supplies the WebSocket URL, call `Target.getTargets` over that socket and attach to the page by ID.

Open `https://example.com/` in the hosted browser before running this example:

```python
import asyncio
import os

from cdpwave import CDPClient


async def main() -> None:
    async with CDPClient.connect(ws_url=os.environ["CDP_URL"]) as client:
        targets = (await client.send("Target.getTargets"))["targetInfos"]
        target = next(
            (t for t in targets if t["type"] == "page" and t["url"] == "https://example.com/"),
            None,
        )
        if target is None:
            raise RuntimeError("Open https://example.com/ in the hosted browser first")

        async with await client.connect_to_page(target["targetId"]) as session:
            result = await session.runtime.evaluate("document.title", return_by_value=True)
            print(result["result"]["value"])  # Example Domain


asyncio.run(main())
```

Exiting this example detaches from the existing tab and closes the connection. The hosted browser and its tab remain open. [Cloudbrowser's connection guide](https://cloudbrowser.tv/docs/connections) shows one way to obtain an authenticated browser-level CDP URL.

## List and connect to pages

```python
pages = await client.get_pages()
for target in pages:
    print(f"{target.target_id} | {target.title} | {target.url}")

if pages:
    session = await client.connect_to_page(pages[0].target_id)
    result = await session.runtime.evaluate("document.title", return_by_value=True)
    print(result["result"]["value"])
    await session.close()
```

## Full example

```python
import asyncio
from cdpwave import CDPClient

async def main() -> None:
    async with await CDPClient.connect(host="localhost", port=9222) as client:
        pages = await client.get_pages()
        for t in pages:
            print(f"  {t.target_id} | {t.type} | {t.title} | {t.url}")

        if pages:
            session = await client.connect_to_page(pages[0].target_id)
            result = await session.runtime.evaluate("document.title", return_by_value=True)
            print(f"Title: {result['result']['value']}")
            await session.close()

asyncio.run(main())
```
