# SmartDraftBoard

Compare players, rank draft picks and check fantasy trade values in ChatGPT,
Claude or a compatible MCP client. Public research covers NFL, NBA, Fantasy
Premier League (FPL), AFL and NRL. Start without an account, API key or roster.

[Set up ChatGPT](https://smartdraftboard.com/assistant-plugin?client=chatgpt#start-here) ·
[Set up Claude](https://smartdraftboard.com/assistant-plugin?client=claude#start-here) ·
[Choose a prompt for your sport](https://smartdraftboard.com/guides/fantasy-ai-prompts)

## Try a question

- Compare Josh Allen and Patrick Mahomes in NFL PPR. Include the period, sources, dates and uncertainty.
- Rank the top 10 NBA point guards by season value in ESPN points scoring. Include the data date.
- Show Erling Haaland’s FPL outlook. Which fixtures, availability and gameweek projection are on file?
- In NBA ESPN points, compare trade values only. I give Jalen Brunson and get Stephen Curry. Skip lineup analysis.
- What was the FPL model’s mean absolute error in the latest available backtest? Explain the units and sample size.

Check the tool result for the scoring system, time period and original data
date. A player can have a scheduled game and no published projection.

| What you want to do | SmartDraftBoard access |
| --- | --- |
| Compare players, rank a position or compare trade values | No account |
| Read your saved leagues and roster facts | Linked account, including Free |
| Optimise a lineup, evaluate roster impact or plan NBA streams | Linked Pro account and supported settings |

Pasted rosters and public Sleeper leagues follow the same access rules.
All tools are read-only. They cannot submit a trade or change a lineup.

## Connect

If SmartDraftBoard is already installed, select it in your chat. In ChatGPT
type `@` and choose SmartDraftBoard. Choose Work if you see separate Chat
and Work options. In Claude, enable the connector in your conversation.

For a custom connection, use **https://smartdraftboard.com/api/mcp**.
In ChatGPT web, choose Plugins → + → Add custom MCP server, create the
connection and install it. In Claude, use Customize → Connectors. Availability
depends on your workspace. A custom server provides the tools only.

For Claude Code, clone this package and run:

```sh
claude --plugin-dir /absolute/path/to/smartdraftboard-plugin
```

Claude reads `.claude-plugin/plugin.json` and `.mcp.json`. Portable plugin clients
read `plugin.json` and `mcp.json`. Both load the skills under `skills/`.

With the package installed, ask “Help me get started with SmartDraftBoard.”
In Claude Code you can also run `/smartdraftboard:setup`,
`/smartdraftboard:fantasy-analysis`, `/smartdraftboard:league-briefing` or
`/smartdraftboard:nba-streaming`. See [Claude setup](docs/claude-connector.md)
and [tool workflows](docs/tool-workflows.md) for scoring examples and recovery.

## Supported tools

The public research tools are `compare_players`, `player_outlook`, `rankings`,
`evaluate_trade`, `weekly_decisions`, `injury_report`, `latest_news`,
`search_players`, `find_sleeper_leagues`, and `model_accuracy`.
`evaluate_trade` is Free for give/get values; adding `roster` or `sleeper`
requires Pro. `analyze_roster` always requires Pro. Do not retry a denied
personalised request as public inputs and describe the result as team advice.
Account-linked tools are described below.

NFL scoring supports PPR, half PPR and standard. NBA supports points, ESPN points,
9-category and 8-category values. AFL supports SuperCoach and Fantasy; NRL uses
SuperCoach; football supports FPL and supplied Fantrax EPL points rules. A public Sleeper league can supply its own supported
scoring and lineup settings. Ambiguous names require clarification.

## NBA daily streaming

`plan_nba_streams` is a Pro decision tool that compares one supplied add/drop
against holding your roster. Active linked Free accounts can use
`list_my_leagues` and `read_my_league` for saved roster/rule facts. These reads
do not require Pro. Player research and value-only comparisons stay Free.
It optimizes each future day's lineup in the loaded NBA week and reports usable
starts, games blocked by stronger starters, lost drop starts and net projected
points. Two useful off-night games can beat four games on crowded days.

Supply the full roster and candidate names with actual league eligibility, exact
starter slots, explicit `points` or `espn_points` scoring, and named acceptable
drops or a confirmed open spot. The baseline is an optimized daily lineup, not
what you have already submitted. Recommendations are conditional on the supplied
rules, availability, waiver clearance and acquisition date. Missing schedules or
projections withhold the comparison. No ownership percentage proves a player is
available in your league.

This version does not optimize categories, custom points, weekly locks, games
caps, Sleeper Lock-In/Game Pick, same-day moves or multiple acquisitions. It does
not include rest-of-season drop value. Only use the tool when the connected server
advertises it. Installing a package does not change the hosted service or grant
account access; use the browser authorization flow to link your own account.

## Fantrax scoring

Fantrax EPL and NBA settings are supported by comparisons, outlooks, rankings,
roster/trade analysis, weekly decisions and accuracy queries. Supply `platform:
"fantrax"` and complete `fantrax` scoring settings. NBA supports custom points
and category sets; EPL re-prices the GAMM stat line, with position-specific
weights and predicted minutes. Missing ghost stats withhold the full total.

EPL lineup analysis requires exact starter slots and player eligibility. It
uses no FPL captain multiplier. EPL season/trade projections and custom-scoring
uncertainty are not available; reference backtests do not validate league scoring.
The app's football Fantrax GAMM column and drawer use the same scorer. No
private Fantrax account access or MLB/NHL/NFL Fantrax integration is claimed.

## Model accuracy

`model_accuracy` accepts scoring and platform. AFL Fantasy has its own benchmark;
FPL Classic, Draft and default Fantrax remain scoring aliases. NFL and NBA host
aliases share PPR and classic-points reference benchmarks, explicitly labelled
when a requested format lacks a separate evaluation. Custom/category scoring
cannot be validated by converting aggregate point error.

New backtest runs record per-stat MAE, RMSE, signed bias and paired sample counts,
including position subsets. Missing forecasts/actuals are excluded, real zeros
are counted, and RMSE pools squared errors. Old rows without counted diagnostics
are labelled unavailable. Published seasonal fits are not untouched holdouts.

FPL attacking signals now account for expected minutes and double gameweeks.
A frozen-default, four-season test measured 0.45% lower MAE over 40,383 forecasts;
reserved confirmation seasons improved 0.37%. This is a modest FPL-specific
historical gain, not proof of future or other-sport improvement.

## Roster settings and uncertainty

Pasted NFL/NBA rosters can include exact `lineupSlots`, including SUPERFLEX and
NBA G/F/UTIL. The result identifies whether seats came from a connected league,
your input, or a default. Screenshots from ESPN/Yahoo can be transcribed by the
assistant; private platform URLs are not authenticated integrations.

Comparisons include availability-adjusted expected scores, all fixtures, expert
rank scope and draft ADP where available. Missing projections prevent an overall
start/sit winner. Head-to-head probabilities are explicitly uncalibrated model
approximations, not guarantees.

Backtests expose evaluation periods, sample sizes and computation dates. Baseline
improvement requires matching periods and counts, and is withheld for zero
baseline error. MAE, interval coverage and outcome percentiles are defined
separately. Aggregate matching is not proof of identical players or significance.

The [setup guide](https://smartdraftboard.com/assistant-plugin) includes a
local question builder and an optional live player comparison.

## Limitations and data

Projections are estimates, not guarantees. Answers label data dates, source
credits, assumptions and unavailable information. Seasonal and weekly estimates
are distinct; an unavailable injury return date can prevent a confident trade
verdict. Incomplete matchup inputs do not produce a win probability. These tools
cannot alter lineups, submit trades, export bulk datasets or place bets.
Interactive MCP cards are not provided. Optional linked access is described below;
its availability follows the server rollout, not the package version.

Only send player names, scoring settings and public league references needed for
the task. Your assistant provider receives tool results under its own policies.
[Privacy](https://smartdraftboard.com/privacy-policy.html) ·
[Terms](https://smartdraftboard.com/terms) ·
[Support](https://smartdraftboard.com/contact) ·
[Setup guide](https://smartdraftboard.com/assistant-plugin)

## Review and packaging

Version 1.11.0 includes five public review cases, three no-tool cases and
three starters. The first five positive cases and all negatives in
`review-cases.json` mirror the manifest. The separate `staged_protected`
checks cover account access, membership and saved data.

Package the portable manifest, MCP configuration, referenced assets, skills,
documentation, cases and license with `plugin.json` at the ZIP root. Keep the
Claude-specific dotfiles in the Claude distribution. Never include credentials
or real league data. The walkthrough is managed in the dashboard so a new
upload cannot overwrite it with a recording of an earlier version.

The MIT license applies to plugin files. Third-party data and the hosted service
have separate terms.

## Optional account access

Production enables `ASSISTANT_PRO_ENABLED`. Removing this flag returns the server
to ten public tools. With the rollout enabled,
`get_assistant_profile` works for active linked Free accounts;
`list_my_leagues` and `read_my_league` work for active linked Free and Pro
accounts and read only owned saved leagues
so the user can select one. `my_weekly_briefing` and `evaluate_my_trade` require
current Pro membership and an explicitly selected owned saved league. Upgrading after
linking does not require a new grant; each call checks current membership.
Free or expired paid membership returns `status: "blocked"`, `error_code: "PRO_REQUIRED"`,
`access.allowed: false` and `data: null` for advanced tools. The completed membership
check uses `isError: false` to preserve this explicit outcome in ChatGPT; it is not
a successful decision. No decision inputs are read, calculated or counted as Pro
activation. Invalid authentication and invalid arguments remain tool errors.

Expired or inactive membership, revoked/expired credentials, wrong ownership
and incomplete evidence do not unlock recommendations.

Link through the assistant client's browser authorization flow on SmartDraftBoard,
review the client origin and read-only scopes, then approve explicitly. Cancel
issues no grant. Revoke from Profile → Settings → Assistant connections; logging
out of the website clears website private state but does not revoke an assistant
grant. Revoke explicitly when disconnecting an assistant. Never paste provider
passwords, cookies, API keys, OAuth codes or tokens into chat.

Scopes are only `assistant:profile:read` and `assistant:leagues:read`. Public
clients use PKCE S256 and token endpoint authentication `none`. Resource audience
is `https://smartdraftboard.com/api/mcp`; operational routes are under
`/api/assistant/oauth/`. Codes last five minutes and are single use; access lasts
fifteen minutes. Refresh rotates, with thirty days inactivity and ninety days
absolute expiry. Refresh downscoping is unsupported: omit scope or repeat the
exact grant set. A smaller set is rejected without consuming the refresh token.

Saved recommendation support currently depends on verified NBA ESPN/Sleeper
roster, eligibility, rules, model and feed captures. Older saved leagues may need
refreshing on the website before recommendations are available. A DB write date
is not original source freshness. Other sport/provider combinations may provide
selection or partial saved facts; this package does not promise universal saved
recommendation support. Saved trade results can compare verified named package
values in the returned period/currency. Incoming platform eligibility remains
unverified: legal lineup impact, overall trade verdict and rest-of-season totals
are unavailable. A value comparison is not a full trade recommendation.

## Privacy and client verification

The assistant provider receives the selected tool inputs and returned account or
saved-league facts under its own policies. SmartDraftBoard records coarse events
and authorized grant use; it does not put tokens, provider credentials or roster
payloads into analytics. Only meaningful advanced Pro successes count as Pro use;
login, upgrade clicks, denials and all-unavailable answers do not.

Claude, ChatGPT and Codex are intended clients, subject to each host's plan,
workspace policy and MCP/OAuth support. Local HTTP/browser fixtures are verified;
this release package does **not** certify actual client sign-in, refresh, reconnect
or directory acceptance. Owner-controlled deployed client checks remain pending.
Package installation, draft PRs and local builds are not deployment or publication.
See [privacy](https://smartdraftboard.com/privacy-policy),
[support](https://smartdraftboard.com/contact) and the setup guide for help.


### Free NBA connections

On the website, an active Free account can save one NBA league, import
or re-import their settings and refresh league facts. NBA connections continue
after Pro expiry. ESPN, Sleeper and Fantrax use their existing supported flows;
Yahoo remains subject to OAuth/companion availability, with manual import as the
fallback. Provider credentials belong only in the website's secure connection flow.
Advanced saved-league decisions and `plan_nba_streams` still require Pro. Existing
public research access is unchanged. The MCP reads saved captures; it does not
refresh a provider account. When source data is stale, direct the user to refresh
on the NBA board and read again. Do not describe a saved timestamp as a live fetch.
Free includes one saved NBA league; Pro allows additional leagues. Existing saved leagues are retained and can still be opened or refreshed. Account MCP tools require explicit OAuth
linking; installing this package alone grants no access.
