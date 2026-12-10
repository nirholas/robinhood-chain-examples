# 11 · MCP agent session (not written yet)

**Status: placeholder.** This folder has no code. The example is meant to be a scripted MCP
client that drives Robinhood Chain tools the way an LLM agent host would.

## Package it would use

[`hood-mcp`](https://github.com/nirholas/robinhood-chain-mcp) 0.1.1 is on npm (checked
2026-12-10). Its `hood-mcp` bin is a read-only data server (Stock Token quotes,
multiplier-correct portfolios, memecoin launches, chain stats) and its `hood-mcp-trading`
bin is a separate, opt-in trading server. Launch the trading one with
`npx -y -p hood-mcp hood-mcp-trading`.

## Planned shape

A short Node script using `@modelcontextprotocol/sdk`'s client to spawn `hood-mcp` over
stdio, list its tools, and call a quote tool, printing the same kind of output as
[example 02](../02-stock-price-sdk) but routed through MCP. Take the tool names from the
`hood-mcp` README rather than from this note.
