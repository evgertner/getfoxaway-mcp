## FoxAway Trip Planner · FoxAway Ltd

Compare flexible dates, choose a meeting city or estimate daily expenses in Claude.

**Download one ZIP** and [upload it in Claude](https://claude.ai/plugins/new/upload). Keep it zipped.

- Already connected to the [getfoxaway.com](https://getfoxaway.com/) connector? [Download the skill](https://github.com/evgertner/getfoxaway-mcp/releases/download/claude-trip-v1.0.0/getfoxaway-trip-skill.zip).
- New to FoxAway Ltd? [Download the plugin with the connector](https://github.com/evgertner/getfoxaway-mcp/releases/download/claude-trip-v1.0.0/getfoxaway-trip-plugin.zip). Review the connection to `https://getfoxaway.com/mcp` and enable it in Claude.

Start a new chat and ask:

> I will be in Lisbon for three days in May. What should I budget for food and local transport for one person? Leave out hotels and airport transfers. Show the daily breakdown and total.

Search needs no account with FoxAway Ltd. Leave out personal and payment details. Estimates can change. FoxAway Ltd may earn commissions on partner links. [Privacy](https://getfoxaway.com/privacy/)

### Claude Code

As an alternative to uploading a ZIP, run these commands in your terminal and restart Claude Code.

```sh
claude plugin marketplace add 'https://github.com/evgertner/getfoxaway-mcp.git#claude-marketplace-v1'
claude plugin install getfoxaway-trip@getfoxaway-com
```

The MIT license covers the instructions, documentation and configuration only. It grants no rights to the brand, logo, hosted service or data.

---

<p align="center"><img src="logo.svg" alt="FoxAway" width="120"></p>

# FoxAway — cheap flights worldwide (MCP server)

FoxAway finds cheap flights from cities worldwide: fares by date or month, the cheapest destinations from a city, price calendars, fares found below a route's usual level, free price alerts, and travel service links. Fares come from recent flight searches; FoxAway does not book or take payments.

- **Server URL:** `https://getfoxaway.com/mcp`
- **Transport:** Streamable HTTP (remote)
- **Authentication:** none — no API key, no sign-in
- **Access:** read-only. See the [privacy policy](https://getfoxaway.com/privacy/) for data handling and log retention.
- **Registry name:** `com.getfoxaway/foxaway`
- **Docs:** https://getfoxaway.com/developers/

This repository holds the public description of the hosted server (README, `server.json`, examples). The server itself runs at the URL above; there is nothing to install or run locally.

## Connect

**Claude.** Settings → Connectors → *Add custom connector* → paste `https://getfoxaway.com/mcp`.

**Any MCP client.** Add a remote server with the URL above:

```json
{
  "mcpServers": {
    "foxaway": {
      "type": "streamable-http",
      "url": "https://getfoxaway.com/mcp"
    }
  }
}
```

Clients that only support stdio can use a bridge such as `npx -y mcp-remote https://getfoxaway.com/mcp`.

## Tools

All tools are read-only and need no authentication.

| Tool | What it does |
|---|---|
| `find_cheap_flights` | Fares on a route: one way or round trip, on a date, in a month or in the next 90 days, within a budget. Without a destination, the cheapest places to fly. |
| `explore_destinations` | Where to fly cheaply from a city when there is no destination yet: by period, budget, region, theme (sea, warm, weekend), mood or trip length. |
| `price_calendar` | Cheapest days of a month on a route, the cheaper months, or up to 20 destinations compared side by side. |
| `deals_now` | Current fares found well below a route's usual level, largest discount first. |
| `trip_brief` | Best months, usual weather of a month, daily costs, customs rules and an airline's baggage allowance. |
| `travel_services` | Links to book hotels, eSIM, travel insurance, airport transfers, excursions and tours for a destination. |
| `follow_price` | A link that sets a free price alert for a route (email or browser notification, no account). Nothing is set until the user opens the link. |
| `flight_status` | Status of one flight: delay, cancellation, terminal, gate, check-in, baggage belt, connection risk. |
| `airport_board` | Departures and arrivals at an airport now, from an hour or tomorrow, with delay and cancellation stats. |

Prices come from recent searches and are not live; each result carries its price age and a FoxAway link to check and book.

## Try asking

- Where can I fly cheaply from London in February?
- Cheapest days to fly to Bangkok in March
- Any flight deals from Berlin this week?
- Is Lisbon, Rome or Athens cheaper in May?
- Alert me when flights from Paris to Tokyo get cheaper
- Is BA117 delayed?

More in [examples/](examples/).

## Links

- Website: https://getfoxaway.com/
- Developer docs: https://getfoxaway.com/developers/
- Privacy policy: https://getfoxaway.com/privacy/
- Terms: https://getfoxaway.com/terms/
- Contact: hello@getfoxaway.com

FoxAway Ltd, England and Wales, company no. 17622950.

## License

The descriptions and examples in this repository are licensed under the [MIT License](LICENSE). The FoxAway name and logo are trademarks of FoxAway Ltd.
