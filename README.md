# WhatIsMyIPer IP lookup (MCP server)

A hosted, read-only [Model Context Protocol](https://modelcontextprotocol.io) server for network lookups. Look up any IPv4 or IPv6 address, see whether it is a Tor exit, an iCloud Private Relay egress or on a VPN/datacenter list, summarise an autonomous system, query DNS, find PTR records and fetch RDAP (WHOIS) registration and abuse contacts.

- **URL:** `https://whatismyiper.com/api/mcp` (Streamable HTTP)
- **Auth:** none. Free with no sign-up at 60 requests a minute. An optional free key from [whatismyiper.com/api](https://whatismyiper.com/api) raises that to 50,000 requests a month; send it as `Authorization: Bearer <key>`.
- **MCP Registry name:** `com.whatismyiper/ip-lookup`
- **Docs:** https://whatismyiper.com/api#mcp · **Privacy:** https://whatismyiper.com/privacy · **Support:** support@whatismyiper.com

This repository holds only the connection config and listing metadata. The server itself is hosted at whatismyiper.com; there is nothing to install or run.

## Tools

All tools are read-only.

| Tool | What it does |
|---|---|
| `lookup_ip` | Country, city, timezone, ASN and organisation for an IPv4/IPv6 address (DB-IP Lite, IPinfo Lite), plus Tor exit, iCloud Private Relay and VPN/datacenter list matches |
| `lookup_asn` | Summary of an autonomous system |
| `dns_lookup` | DNS records through Cloudflare, Google or Quad9 |
| `reverse_dns` | PTR records for an address |
| `whois_lookup` | RDAP (WHOIS) registration and abuse contacts for an IP or ASN |
| `data_status` | Freshness of each data source |

Every answer names its data source. A `null` field means "not checked" (the source was missing or stale), never "no".

## Add it to your client

**Cursor** (`~/.cursor/mcp.json` or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "whatismyiper": {
      "url": "https://whatismyiper.com/api/mcp"
    }
  }
}
```

**Claude Code:**

```sh
claude mcp add --transport http whatismyiper https://whatismyiper.com/api/mcp
```

**Claude (web and desktop):** add it from the [connector directory](https://claude.ai/directory/whatismyiper-ip-lookup), or as a custom connector with the URL above.

**VS Code** (`.vscode/mcp.json`):

```json
{
  "servers": {
    "whatismyiper": {
      "type": "http",
      "url": "https://whatismyiper.com/api/mcp"
    }
  }
}
```

## Example prompts

- "Where is 1.1.1.1 and who runs it?"
- "Is 185.220.101.1 a Tor exit?"
- "Show the MX records for example.com"
- "Who is the abuse contact for AS13335?"

## License

The config files in this repository are MIT licensed. Lookup data comes from DB-IP Lite (CC BY 4.0), IPinfo Lite (CC BY-SA 4.0) and public Tor, Apple and X4B lists; see each answer's `meta.attribution`.
