# Google Ads Management Agent

An ADK agent for Google Ads campaign analysis, auditing, and optimization using the Google Ads API.

## What It Does

This agent connects to a Google Ads account via the API and provides:

- **Account Summary** — Total spend, conversions, CPA, ROAS for any date range
- **Campaign Performance** — All campaigns ranked by spend with key metrics
- **Wasted Spend Analysis** — Search terms with clicks but zero conversions
- **Quality Score Audit** — Distribution across all keywords with improvement recommendations
- **Optimization Recommendations** — Google's own suggestions with projected conversion lift

## Create a project from this template

This repo is a template for Google's [Agents CLI](https://github.com/google/agents-cli). It needs [uv](https://docs.astral.sh/uv/).

```bash
uvx google-agents-cli create my-ads-agent -a itallstartedwithaidea/google-ads-agent-template
cd my-ads-agent
agents-cli install
agents-cli playground
```

The agent only reads data. It has no tool that changes a campaign, budget or bid.

## Setup

### Prerequisites

- A Google Ads API developer token ([apply here](https://developers.google.com/google-ads/api/docs/get-started/dev-token))
- OAuth2 credentials for the Google Ads API
- A Google Ads account with campaign data
- A Google Cloud project, or a Gemini API key

### Environment variables

Add these to the project's `.env`:

```bash
GOOGLE_ADS_DEVELOPER_TOKEN="your-developer-token"
GOOGLE_ADS_CLIENT_ID="your-oauth-client-id"
GOOGLE_ADS_CLIENT_SECRET="your-oauth-client-secret"
GOOGLE_ADS_REFRESH_TOKEN="your-refresh-token"
GOOGLE_ADS_CUSTOMER_ID="1234567890"
GOOGLE_ADS_LOGIN_CUSTOMER_ID="your-manager-account-id"  # only when signing in through a manager account
```

The agent uses the `google-ads` Python client (35.0 or newer, Google Ads API v26), which reads these with `GoogleAdsClient.load_from_env()`.

## Example Interactions

**User:** "Show me my account performance for the last 30 days"

**Agent:** Calls `get_account_summary(date_range="LAST_30_DAYS")`, presents spend, conversions, CPA, ROAS with analysis.

**User:** "Run a full audit of my account"

**Agent:** Chains 5 tool calls: account summary → campaign list → wasted spend → quality scores → recommendations. Presents structured findings with severity ratings.

**User:** "Where am I wasting money?"

**Agent:** Calls `find_wasted_spend()`, identifies search terms with zero conversions, calculates total waste, recommends negative keywords.

## Use Buddy without any setup

This project is open source and runs with your own Google Ads API credentials. If you would rather skip that, **[Buddy by Ahmeego](https://ahmeego.com)** is our hosted Google Ads agent:

- **Inside Claude, Cursor or Gemini CLI:** add the connector `https://mcp.ahmeego.com/mcp` and sign in with Google ([setup guide](https://ahmeego.com/docs/mcp/))
- **On the web:** [ahmeego.com](https://ahmeego.com)
- **On your phone:** [iPhone and Android](https://ahmeego.com/apps/)

Buddy reads Google Ads, Analytics and Search Console, and shows you every change before it is made.

## Architecture

```
User → ADK Agent → Google Ads API (GAQL queries)
                 → Gemini (analysis + recommendations)
```

The agent uses GAQL (Google Ads Query Language) to pull live data, then Gemini analyzes the results and provides expert-level recommendations.

## About

Created by [John Williams](https://itallstartedwithaidea.com) of It All Started With An Idea. The hosted version of this agent is [Buddy by Ahmeego](https://ahmeego.com/).

For Google Ads skills that work in Claude Code, Cursor and Gemini CLI, see [Agent Skills](https://github.com/itallstartedwithaidea/agent-skills).

## License

Apache-2.0
