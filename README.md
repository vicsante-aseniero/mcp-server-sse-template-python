# MCP Stream HTTP Server Template (Python)

A Model Context Protocol (MCP) server implementation in Python that provides weather forecast and alerts using the National Weather Service (NWS) API. This template uses **SSE (Server-Sent Events)** transport, making it suitable for standard MCP clients and cloud deployments.

## Overview

This project is a Python port of the [Rust MCP Server Template](https://github.com/jairosoft-com/mcp-server-template-rust).

## Features

- **Weather Alerts**: Get active weather alerts for any US state
- **Weather Forecasts**: Get detailed forecasts using latitude/longitude coordinates
- **SSE Transport**: Standard MCP Host to Client communication (Single `/sse` endpoint for both GET and POST)
- **Developer Ready**: CORS enabled for easy connection with inspector tools
- **Docker Support**: Fully containerized
- **Async**: Built with `httpx` and `starlette` for high performance

## Prerequisites

- Python 3.10+
- `uv` (recommended) or `pip`
- Docker (optional)

## Installation

### Local Development

1. Install dependencies:
   ```bash
   uv venv
   source .venv/bin/activate
   uv pip install -e .
   ```

2. Run the server:
   ```bash
   python -m mcp_server.server
   # OR with uvicorn directly
   uvicorn mcp_server.server:app --port 8000
   ```

### Docker

1. Build:
   ```bash
   docker build -t mcp-server-python .
   ```

2. Run:
   ```bash
   docker run -p 8000:8000 mcp-server-python
   ```

## Usage

Connect via MCP Inspector:
```bash
npx @modelcontextprotocol/inspector http://localhost:8000/sse
```
