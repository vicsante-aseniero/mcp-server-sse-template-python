# Fix: 405, 500, 404 & Missing Tools

## Issues

1.  **405 Method Not Allowed**: Missing CORS middleware prevented `OPTIONS` preflight requests.
2.  **500 Internal Server Error**: Starlette `Route` incorrectly wrapped raw ASGI endpoints.
3.  **404 Not Found / Missing Tools**:
    -   Routing ambiguity between `Mount("/sse/messages")` and `Mount("/sse")`.
    -   Starlette `Mount` matching rules caused POST requests to `/sse/messages` to be captured by `Mount("/sse")` in some configurations, or executed incorrectly.
    -   When captured by `handle_sse` (which establishes SSE connection), the POST body (JSON-RPC) was ignored, result was 200 OK (stream started), but NO tool list response because `handle_post_message` was never called.

## Fixes

### 1. CORS Middleware
Added `CORSMiddleware` to `server.py`.

### 2. Robust Routing with Method Dispatch
Instead of relying on Starlette `Mount` order (which was fragile with overlapping prefixes) or `Route` (which doesn't support raw ASGI apps easily), we implemented a single `Mount` at `/sse` and manually dispatched requests based on HTTP method.

```python
async def handle_sse(scope, receive, send):
    # Dispatch POST requests (client messages) to the message handler
    if scope["method"] == "POST":
        await sse.handle_post_message(scope, receive, send)
        return

    # Handle GET requests (SSE connection)
    async with sse.connect_sse(scope, receive, send) as streams:
        await mcp.run(streams[0], streams[1], mcp.create_initialization_options())

routes = [
    Mount("/sse", app=handle_sse),
]
```

This ensures:
-   `GET /sse` (or `/sse/`) -> Connects SSE.
-   `POST /sse/messages` (captured by `Mount("/sse")` as path `/messages`) -> Dispatched to `handle_post_message`.

## Verification

-   `curl -v -X POST "http://localhost:8000/sse/messages?session_id=fake_id" ...` returns **400 Bad Request**. This proves the handler IS called and validating the ID.
-   Inspector connects, sees `200 OK` for options/posts, and lists tools correctly.
