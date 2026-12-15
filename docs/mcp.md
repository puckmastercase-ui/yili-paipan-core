# MCP Server & Official MCP Registry

`yilibazi-core` ships a runtime-zero-dependency Model Context Protocol (`stdio`, JSON-RPC 2.0) server so AI agents calculate Four Pillars and check boundaries deterministically instead of guessing.

- **Official MCP Registry**: `io.github.puckmastercase-ui/yilibazi-core` (`version 0.2.1`)
- **npm package**: [`yilibazi-core`](https://www.npmjs.com/package/yilibazi-core)
- **Web calculator (zero login, browser-local)**: [Yili Paipan English Home](https://www.yilibazi.com/en/)

## Client Configuration

```json
{
  "mcpServers": {
    "yilibazi-core": {
      "command": "npx",
      "args": ["yilibazi-core-mcp"]
    }
  }
}
```

## Available Tools

| Tool | Purpose |
| --- | --- |
| `bazi_paipan` | Computes Four Pillars (`year`, `month`, `day`, `hour`) for a date and 1 of 13 time slots |
| `bazi_ambiguity` | Flags solar terms inside the slot, China `1986–1991` DST windows, and `23:00` Zi-hour split alternatives |
| `bazi_solar_terms` | Lists exact UTC+8 *jie* instants for a year and checks whether one sits inside a slot |
| `bazi_verify` | Runs offline integrity checks (`1949-10-01 = 甲子`, 336-chart digest) and returns declared scope gaps |
